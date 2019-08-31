# Summary

アプリケーションは正しく三角形描画を行えるようになりました。しかし、いまだプロパティをハンドリングできない状況が起こりえます。ウィンドウサーフェイスの変更され、スワップチェーンとの互換性が失われる可能性があります。これが発生する理由の１つは、ウィンドウサイズの変更です。このイベントをキャッチして、スワップチェーンの再生性をする必要があります。

## 修正フロー
次のようなフローで修正していきます

- スワップチェーン再生成機能を実装
- スワップチェーン状態の検出を行う
	- 状態が最適出ない場合はスワップチェーン再生性を行う
- ウィンドウのリサイズの検出を行う
	- ウィンドウのリサイズが行われた場合はスワップチェーン再生性を行う
	- ウィンドウ最小化の際は動作を一時停止する

# スワップチェーン再生成

`recreateSwapchain`関数を作成し、`createSwapChain`とスワップチェーンまたはウィンドウサイズに関わる全てのオブジェクト作成関数を呼び出してください。

```cpp
void HelloTriangleApplication::recreateSwapChain()
{
	vkDeviceWaitIdle(device);

	createSwapChain();
	createImageViews();
	createRenderPass();
	createGraphicsPipeline();
	createFramebuffers();
	createCommandBuffers();
}
```

[`vkDeviceWaitIdle`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkDeviceWaitIdle.html)を最初に呼び出します。これは、使用中(かもしれない)のリソースに触れることは避けるためです。

## swapchain cleanup

スワップチェーン再生成の前に古いスワップチェーン(とそれに関係するオブジェクト)のクリーンアップを行います。スワップチェーンクリーンアップを行う`cleanupSwapChain()`関数を作成してください

```cpp
void cleanupSwapChain() {

}

void recreateSwapChain() {
	vkDeviceWaitIdle(device);

	cleanupSwapChain();

	createSwapChain();
	createImageViews();
	createRenderPass();
	createGraphicsPipeline();
	createFramebuffers();
	createCommandBuffers();
}
```

スワップチェーンの一部として再生成された全てのオブジェクトのクリーンアップコードを`cleanup`から`cleanupSwapChain`へ移動し、リフレッシュします。

```cpp
void HelloTriangleApplication::cleanupSwapChain()
{
	for (size_t i = 0; i < swapChainFramebuffers.size(); i++) {
		vkDestroyFramebuffer(device, swapChainFramebuffers[i], nullptr);
	}

	vkFreeCommandBuffers(
		device,
		commandPool,
		static_cast<uint32_t>(commandBuffers.size()),
		commandBuffers.data());

	vkDestroyPipeline(device, graphicsPipeline, nullptr);
	vkDestroyPipelineLayout(device, pipelineLayout, nullptr);
	vkDestroyRenderPass(device, renderPass, nullptr);

	for (size_t i = 0; i < swapChainImageViews.size(); i++) {
		vkDestroyImageView(device, swapChainImageViews[i], nullptr);
	}

	vkDestroySwapchainKHR(device, swapChain, nullptr);
}

void HelloTriangleApplication::cleanup()
{
	cleanupSwapChain();

	for (rsize_t i = 0; i < MAX_FRAMES_IN_FLIGHT; i++) {
		vkDestroySemaphore(device, renderFinishedSemaphores[i], nullptr);
		vkDestroySemaphore(device, imageAvailableSemaphores[i], nullptr);
		vkDestroyFence(device, inFlightFences[i], nullptr);
	}

	vkDestroyCommandPool(device, commandPool, nullptr);

	vkDestroyDevice(device, nullptr);

	if (enableValidationLayers) {
		DestroyDebugUtilsMessengerEXT(instance, debugMessenger, nullptr);
	}

	vkDestroySurfaceKHR(instance, surface, nullptr);
	vkDestroyInstance(instance, nullptr);

	glfwDestroyWindow(window);

	glfwTerminate();
}
```

[`vkFreeCommandBuffers`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkFreeCommandBuffers.html)関数はコマンドを解放することができます。スワップチェーンクリーンアップにおいてはコマンドプールは解放する必要はありません。

## ウィンドウサイズ問い合わせ
ウィンドウリサイズプロパティのハンドリングのため、現在のフレームバッファのサイズを問い合わせ、スワップチェーンイメージの（新しい）正しいサイズを確認する必要があります。このために`chooseSwapExtent()`関数を変更して実際のサイズを取得します。

```cpp
// スワップチェーンの解像度を決定する
VkExtent2D HelloTriangleApplication::chooseSwapExtent(const VkSurfaceCapabilitiesKHR& capabilities)
{
	if (capabilities.currentExtent.width != std::numeric_limits<uint32_t>::max()) {
		return capabilities.currentExtent;
	}
	else {
		int width, height;
		glfwGetFramebufferSize(window, &width, &height);

		VkExtent2D actualExtent = {
			static_cast<uint32_t>(width),
			static_cast<uint32_t>(height),
		};

		actualExtent.width = std::max(capabilities.minImageExtent.width, std::min(capabilities.maxImageExtent.width, actualExtent.width));
		actualExtent.height = std::max(capabilities.minImageExtent.height, std::min(capabilities.maxImageExtent.height, actualExtent.height));

		return actualExtent;
	}
}
```

以上でスワップチェーン再生成コードの実装は完了です。

# スワップチェーン最適化

現在までの実装での問題点は、全てのレンダリングを新しいスワップチェーン生成前にストップする必要があることです。

この問題を解決するために、古いスワップチェーンの実行中か描画命令がイメージを描いている間に新しいスワップチェーンを作成するようにします

## スワップチェーン状態検出

スワップチェーン再生成が必要なときと新しい関数`recreateSwapChain`を呼び出すタイミングを見つけ出す必要があります。幸運なことに、Vulkanはたいていスワップチェーンがプレゼンテーション中に適切ではなくなったことを通知してくれます。[`vkAcquireNextImageKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkAcquireNextImageKHR.html)と[`vkQueuePresentKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkQueuePresentKHR.html)関数はこれを示すための特別な値を返します。

- `VK_ERROR_OUT_OF_DATE_KHR`
	- スワップチェーンはサーフェイスと不適合となり、レンダリングに使用することが出来なくなります
	- たいていウィンドウサイズを変更すると発生します
- `VK_SUBOPTIMAL_KHR`
	- スワップチェーンはサーフェイスに表示をすることが可能なままです。
	- しかし、サーフェイスプロパティは完全に一致していません

### イメージ取得時のチェック

`drawframe()`関数内の[`vkAcquireNextImageKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkAcquireNextImageKHR.html)実行結果を確認し、スワップチェーンがサーフェイスと不適合になっていた場合にスワップチェーンを再生成するように修正します。

また、この時点で描画を打ち切った場合、フェンスは永遠に[`vkQueueSubmit`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkQueueSubmit.html)にサブミットされません。また、待機している時に予期しないステートになっています。この問題を解決するため、[`vkResetFences`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkResetFences.html)を[`vkQueueSubmit`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkQueueSubmit.html)の直前に移動させます。

```cpp
void HelloTriangleApplication::drawFrame()
{
	vkWaitForFences(device, 1, &inFlightFences[currentFrame], VK_TRUE, UINT64_MAX);
	// ここにあったvkResetFenceを下部に移動させた

	uint32_t imageIndex;
	VkResult result = vkAcquireNextImageKHR(
		device,
		swapChain,
		UINT64_MAX,
		imageAvailableSemaphores[currentFrame],
		VK_NULL_HANDLE,
		&imageIndex);

	if (result == VK_ERROR_OUT_OF_DATE_KHR) {
		recreateSwapChain();
		return;
	}
	else if (result != VK_SUCCESS && result != VK_SUBOPTIMAL_KHR) {
		throw std::runtime_error("failed to acuire swap chain image!");
	}

	// ...略

	// vkResetFencesをvkQueueSubmit直前に移動させた
 vkResetFences(device, 1, &inFlightFences[currentFrame]);

	if (vkQueueSubmit(graphicsQueue, 1, &submitInfo, inFlightFences[currentFrame]) != VK_SUCCESS) {
		throw std::runtime_error("failed to submit draw command buffer!");
	}

	// ...略
}
```

### プレゼンテーション時のチェック

次に、`drawframe()`関数内の[`vkQueuePresentKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkQueuePresentKHR.html)実行結果を確認し、スワップチェーンが最適な状態であるかを確認します。

この時点ではすでにイメージの取得をしているため、スワップチェーンが最適でない場合も実行をすることにします。

```cpp
void HelloTriangleApplication::drawFrame()
{
	result = vkQueuePresentKHR(presentQueue, &presentInfo);
	if (result == VK_ERROR_OUT_OF_DATE_KHR || result == VK_SUBOPTIMAL_KHR) {
		recreateSwapChain();
	}
	else if (result != VK_SUCCESS) {
		throw std::runtime_error("failed to present swap chain image!");
	}

	currentFrame = (currentFrame + 1) % MAX_FRAMES_IN_FLIGHT;
}
```

# ウィンドウのリサイズ

多くのドライバとプラットフォームが`VK_ERROR_OUT_OF_DATE_KHR`をウィンドウリサイズ後に自動的にトリガーしますが、これは発生が保証されません。よって、いくつかのコードを追加し、明示的にリサイズをハンドルするようにします。

## リサイズを検出する

最初にリサイズが発生したときのフラグ変数メンバーを追加します。

```cpp
bool framebufferResized = false;
```

`drawFrame`関数にてフラグをチェックするように修正します。

```cpp
void HelloTriangleApplication::drawFrame()
{
	// ...略
	result = vkQueuePresentKHR(presentQueue, &presentInfo);
	if (result == VK_ERROR_OUT_OF_DATE_KHR || result == VK_SUBOPTIMAL_KHR || framebufferResized) {
		framebufferResized = false;
		recreateSwapChain();
	}
	else if (result != VK_SUCCESS) {
		throw std::runtime_error("failed to present swap chain image!");
	}
	// ...略
}
```

[`vkQueuePresentKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkQueuePresentKHR.html)のあとにチェック処理を実行することは、セマフォが一貫したステートを確保するために重要です。そうでない場合、シグナルされたセマフォが適切に待機することはありません。

先程言ったように、[`vkQueuePresentKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkQueuePresentKHR.html)の結果チェックによるウィンドウリサイズチェックは完璧ではありません。実際のリサイズ検出は、GLFWフレームワーク内の[`glfwSetFramebufferSizeCallback`](https://www.glfw.org/docs/latest/group__window.html#ga3203461a5303bf289f2e05f854b2f7cf)関数を使用してコールバックをセットアップします

```cpp
void HelloTriangleApplication::initWindow()
{
	glfwInit();

	glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);

	window = glfwCreateWindow(WIDTH, HEIGHT, "Vulkan", nullptr, nullptr);
	glfwSetWindowUserPointer(window, this);
	glfwSetFramebufferSizeCallback(window, framebufferResizeCallback);
}

void HelloTriangleApplication::framebufferResizeCallback(GLFWwindow* window, int width, int height)
{
		auto app = reinterpret_cast<HelloTriangleApplication*>(glfwGetWindowUserPointer(window));
		app->framebufferResized = true;
}
```

`static`関数をコールバックとして作成した理由は、GLFWがどのように`HelloTriangleApplication`インスタンスを指す`this`を用いた適切なメンバー関数呼び出しをするかを知らないためです。  
しかし、コールバック内の[`GLFWwindows`](https://www.glfw.org/docs/latest/group__window.html#ga3c96d80d363e67d13a41b5d1821f3242)への参照を取得し、任意のポインタを内部へ格納することを可能にする別のGLFW関数[`glfwSetWindowUserPointer`](https://www.glfw.org/docs/latest/group__window.html#ga3d2fc6026e690ab31a13f78bc9fd3651)があります。

この値はコールバック内で[`glfwSetWindowUserPointer`](https://www.glfw.org/docs/latest/group__window.html#ga3d2fc6026e690ab31a13f78bc9fd3651)を用いて取得し、適切なフラグを設定できます

プログラムを開始してウィンドウサイズを変更し、フレームバッファが確実にウィンドウと適応したサイズに変更されているかどうかを確認してください。

## ウィンドウ最小化

ウィンドウを最小化させた場合、フレームバッファのサイズが`0`となる特殊ケースになります。このチュートリアルでは、`recreateSwapChain`関数を拡張して、ウィンドウが再び前景になるまでポーズすることにより制御します。

```cpp
void HelloTriangleApplication::recreateSwapChain()
{
	int width = 0, height = 0;
	while (width == 0 || height == 0) {
		glfwGetFramebufferSize(window, &width, &height);
		glfwWaitEvents();
	}

	vkDeviceWaitIdle(device);

	createSwapChain();
	createImageViews();
	createRenderPass();
	createGraphicsPipeline();
	createFramebuffers();
	createCommandBuffers();
}
```

以上でVulkanの初期化処理は完了です。
