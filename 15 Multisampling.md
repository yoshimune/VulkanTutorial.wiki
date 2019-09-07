# Summary

本チャプターでは、アンチエイリアシングの手法の１つであるマルチサンプリングアンチエイリアシングを実装します。

## エイリアシング

プログラムは、いま複数のLODでテクスチャをロードすることが出来ます。これはカメラから遠い時に見た目を改善します。イメージはとてもなめらかです。しかし、よく見ると、のこぎりのようなパターンのジャギーがジオメトリのエッジにあることに気づきます。これは特に、最初のほうにレンダリングしたような正方形のときによくわかります。

[![Image from Gyazo](https://i.gyazo.com/fe7e5aec9a34db632a3ca8bb6a9a52f5.png)](https://gyazo.com/fe7e5aec9a34db632a3ca8bb6a9a52f5)  
※[Multisampling - Vulkan Tutorial](https://vulkan-tutorial.com/en/Multisampling)より

この好ましくない影響は「エイリアシング」とよばれます。また、これはレンダリングできるピクセルの限界を表します。無限の解像度をもったディスプレイはないので、常にいくつかの範囲が見えます。これを改善するいくつかの方法があります。また、このチャプターではより有名な方法:[Multisample anti-aliasing](https://en.wikipedia.org/wiki/Multisample_anti-aliasing)(MSAA)に焦点をあてます。

## MSAA

普通のレンダリングでは、ピクセルのカラーは単一のサンプルポイントから決定されます。サンプルポイントは多くの場合ターゲットピクセルの中央です。もし描画ラインの一部がピクセルの中央を通過した場合は、サンプリングされません。ピクセルはブランクのままで、階段状のジャギーがでます。

[![Image from Gyazo](https://i.gyazo.com/bd626d921b5a0836a4482d494eec35e7.png)](https://gyazo.com/bd626d921b5a0836a4482d494eec35e7)  
※[Multisampling - Vulkan Tutorial](https://vulkan-tutorial.com/en/Multisampling)より

MSAAでやっていることは、ピクセルごとに複数のサンプルポイントを使って最終的なカラーを決定することです。予想されることは、より多くのサンプルはより良い結果をもたらします。しかし、より計算に時間がかかるようになります。

[![Image from Gyazo](https://i.gyazo.com/310a665341781f567b74c8b5775676f2.png)](https://gyazo.com/310a665341781f567b74c8b5775676f2)  
※[Multisampling - Vulkan Tutorial](https://vulkan-tutorial.com/en/Multisampling)より

今回の実装では、最大で使用できるサンプルポイントを使うことに集中します。アプリケーションによってこれは常にベストなアプローチになるとは限りません。また、少ないサンプル数を使うほうがパフォーマンス改善に役立つかもしれません。

# Getting available sample count

ハードウェアがどのくらいサンプリングできるかを決定することから始めます。もっともモダンなGPUは少なくとも8サンプルをサポートしています。しかし、この数字はどこでも同じものが保証されているというわけではありません。

## サンプリング数を取得

MSAAのサンプル数を保持するクラスメンバーを追加します

```cpp
VkSampleCountFlagBits msaaSamples = VK_SAMPLE_COUNT_1_BIT;
```

デフォルトでは、ピクセルごとに１つのサンプリングのみ行うようにします。これはマルチサンプリングしていないのと同じです。この場合、最終画像は変わりません。

サンプルする正確な最大数は、選択した物理デバイスに関連する[`VkPhysicalDeviceProperties`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPhysicalDeviceProperties.html)から抽出することができます。

今回、デプスバッファを使用しています。よって、カラーと深度の両方のサンプルカウントを考慮する必要があります。カラーとデプスでより低い数値の方がサポート可能な最大値になります。
この情報をフェッチする関数`getMaxUsableSampleCount()`を追加します。

```cpp
// MSAAサンプリング数を取得する
VkSampleCountFlagBits HelloTriangleApplication::getMaxUsableSampleCount()
{
	VkPhysicalDeviceProperties physicalDeviceProperties;
	vkGetPhysicalDeviceProperties(physicalDevice, &physicalDeviceProperties);

	VkSampleCountFlags counts = std::min(
		physicalDeviceProperties.limits.framebufferColorSampleCounts,
		physicalDeviceProperties.limits.framebufferDepthSampleCounts);

	if (counts & VK_SAMPLE_COUNT_64_BIT) { return VK_SAMPLE_COUNT_64_BIT; }
	if (counts & VK_SAMPLE_COUNT_32_BIT) { return VK_SAMPLE_COUNT_32_BIT; }
	if (counts & VK_SAMPLE_COUNT_16_BIT) { return VK_SAMPLE_COUNT_16_BIT; }
	if (counts & VK_SAMPLE_COUNT_8_BIT) { return VK_SAMPLE_COUNT_8_BIT; }
	if (counts & VK_SAMPLE_COUNT_4_BIT) { return VK_SAMPLE_COUNT_4_BIT; }
	if (counts & VK_SAMPLE_COUNT_2_BIT) { return VK_SAMPLE_COUNT_2_BIT; }

	return VK_SAMPLE_COUNT_1_BIT;
}
```

この関数を使用して、物理デバイス選定処理中に`msaaSample`変数をセットします。
このため、`pickPhysicalDevice`関数を少しだけ修正します。

```cpp
void HelloTriangleApplication::pickPhysicalDevice()
{
	//...略
	for (const auto& device : devices) {
		if (isDeviceSuitable(device)) {
			physicalDevice = device;
			msaaSamples = getMaxUsableSampleCount();
			break;
		}
	}
	//...略
}
```

# Setting up a render target

MSAAでは、それぞれのピクセルはオフスクリーンバッファでサンプリングされます。これはスクリーンにレンダリングされます。

この新しいバッファはレンダリング先である正規のイメージとは少し違います。これらはピクセルごとに１つ以上のサンプルを保存できる必要があります。

このマルチサンプリングされたバッファを作成し、そこからデフォルトのフレームバッファ（ピクセルごとに単一のサンプルを格納するもの）に分解されなくてはなりません

## マルチサンプリングされたイメージを用意する

マルチサンプリングされたイメージを作成します。  
同時に有効な１つの描画オペレーションはひとつなので、１つのレンダーターゲットだけ必要です。

このイメージを管理するクラスメンバーを追加します。

```cpp
VkImage colorImage;
VkDeviceMemory colorImageMemory;
VkImageView colorImageView;
```

### createImage()修正

上記の新しいイメージはピクセルごとに望ましいサンプル数を格納します。よって、イメージ作成処理中に、この数値を`VkImageCreateInfo`に渡します。

しかし、現在の`createImage`関数はサンプル数が1で固定になっています。そこで、`numSamples`パラメータの追加によって修正します。

```cpp
// カラーリソースを作成する
// イメージ作成
void HelloTriangleApplication::createImage(
	uint32_t width,
	uint32_t height,
	uint32_t mipLevels,
	VkSampleCountFlagBits numSamples,
	VkFormat format,
	VkImageTiling tiling,
	VkImageUsageFlags usage,
	VkMemoryPropertyFlags properties,
	VkImage& image,
	VkDeviceMemory& imageMemory)
{
	// イメージ情報設定
	VkImageCreateInfo imageInfo = {};
	imageInfo.sType = VK_STRUCTURE_TYPE_IMAGE_CREATE_INFO;
	imageInfo.imageType = VK_IMAGE_TYPE_2D;
	imageInfo.extent.width = width;
	imageInfo.extent.height = height;
	imageInfo.extent.depth = 1;
	imageInfo.mipLevels = mipLevels;
	imageInfo.arrayLayers = 1;
	imageInfo.format = format;
	imageInfo.tiling = tiling;
	imageInfo.initialLayout = VK_IMAGE_LAYOUT_UNDEFINED;
	imageInfo.usage = usage;
	imageInfo.sharingMode = VK_SHARING_MODE_EXCLUSIVE;
	imageInfo.samples = numSamples;	//修正
	imageInfo.flags = 0;	//Optimal

	// ...略
}
```

`createImage`関数の呼び出し元も修正してください。サンプリング数は`VK_SAMPLE_COUNT_1_BIT`を指定します（後に適切な値に変更します）

### マルチサンプリングカラーバッファを作成

マルチサンプリングカラーバッファを作成します。`createColorResources`関数を追加し、`msaaSamples`をここで`createImage`関数へのパラメータとして使用します。

今回は、１つのミップレベルのみを使います。これは、イメージのピクセルごとに複数のサンプルがある場合、Vulkan仕様によって施行されるためです。

また、このカラーバッファはミップマップを必要としません。テクスチャとして使用されないためです。

```cpp
// カラーリソースを作成する
void HelloTriangleApplication::createColorResources() {
	VkFormat colorFormat = swapChainImageFormat;

	createImage(
		swapChainExtent.width,
		swapChainExtent.height,
		1,
		msaaSamples,
		colorFormat,
		VK_IMAGE_TILING_OPTIMAL,
		VK_IMAGE_USAGE_TRANSIENT_ATTACHMENT_BIT | VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT,
		VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT,
		colorImage,
		colorImageMemory);

	colorImageView = createImageView(colorImage, colorFormat, VK_IMAGE_ASPECT_COLOR_BIT, 1);

	transitionImageLayout(
		colorImage,
		colorFormat,
		VK_IMAGE_LAYOUT_UNDEFINED,
		VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL,
		1);
}
```

一貫性のため、`createDepthResources`の前にこの関数を呼び出します

```cpp
void HelloTriangleApplication::initVulkan()
{
	// ...略
	createColorResources();
	createDepthResource();
	// ...略
}
```

### レイアウト遷移チェック修正

新しく作成したカラーイメージは遷移パスを`VK_IMAGE_LAYOUT_UNDEFINED`から`VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL`を使用していることに気づいたかもしれません。これは新しく扱うケースです。`transitionImageLayout`関数を更新してこれを考慮しましょう

```cpp
// イメージレイアウト遷移
void HelloTriangleApplication::transitionImageLayout(
	VkImage image,
	VkFormat format,
	VkImageLayout oldLayout,
	VkImageLayout newLayout,
	uint32_t mipLevels)
{
	//...略
	else if (oldLayout == VK_IMAGE_LAYOUT_UNDEFINED && newLayout == VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL) {
		barrier.srcAccessMask = 0;
		barrier.dstAccessMask = VK_ACCESS_COLOR_ATTACHMENT_READ_BIT | VK_ACCESS_COLOR_ATTACHMENT_WRITE_BIT;
		sourceStage = VK_PIPELINE_STAGE_TOP_OF_PIPE_BIT;
		destinationStage = VK_PIPELINE_STAGE_COLOR_ATTACHMENT_OUTPUT_BIT;
 	}
	// ...略
}
```

### デプスバッファ修正

マルチサンプリングされたカラーバッファが配置されたので、深度を処理します。
`createDepthResources`を修正し、デプスバッファに使用されるサンプル数を更新します。

```cpp
// デプスリソースを作成する
void HelloTriangleApplication::createDepthResource()
{
	// ...略
	createImage(
		swapChainExtent.width,
		swapChainExtent.height,
		1,
		msaaSamples,
		depthFormat,
		VK_IMAGE_TILING_OPTIMAL,
		VK_IMAGE_USAGE_DEPTH_STENCIL_ATTACHMENT_BIT,
		VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT,
		depthImage,
		depthImageMemory);
	//...略
}
```

### リソース解放

マルチサンプリングイメージの解放処理を実装します。

```cpp
void HelloTriangleApplication::cleanupSwapChain()
{
	vkDestroyImageView(device, colorImageView, nullptr);
	vkDestroyImage(device, colorImage, nullptr);
	vkFreeMemory(device, colorImageMemory, nullptr);
	//...略
}
```

また、`recreateSwapChain`を更新して、新しいカラーイメージが、ウィンドウリサイズ時に正しい解像度で再生成されるようにします。

```cpp
void HelloTriangleApplication::recreateSwapChain()
{
	//...略
	createGraphicsPipeline();
	createColorResources();
	createDepthResource();
	// ...略
}
```

# Adding new attachments

一通りMSAAのセットアップを行いました。この新しいリソースをグラフィックスパイプライン、フレームバッファ、レンダーパス内で使用する必要があります。そして結果を見ましょう。

## アタッチメントディスクリプション修正

レンダーパスから始めます。`createRenderPass`を修正し、カラーとデプスアタッチメント作成情報構造体を更新してください

```cpp
void HelloTriangleApplication::createRenderPass()
{
	VkAttachmentDescription colorAttachment = {};
	colorAttachment.format = swapChainImageFormat;
	colorAttachment.samples = msaaSamples;		// 修正
	colorAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
	colorAttachment.storeOp = VK_ATTACHMENT_STORE_OP_STORE;
	colorAttachment.stencilLoadOp = VK_ATTACHMENT_LOAD_OP_DONT_CARE;
	colorAttachment.stencilStoreOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
	colorAttachment.initialLayout = VK_IMAGE_LAYOUT_UNDEFINED;
	colorAttachment.finalLayout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL;	// 修正

	VkAttachmentDescription depthAttachment = {};
	depthAttachment.format = findDepthFormat();
	depthAttachment.samples = msaaSamples;		// 修正
	depthAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
	depthAttachment.storeOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
	depthAttachment.stencilLoadOp = VK_ATTACHMENT_LOAD_OP_DONT_CARE;
	depthAttachment.stencilStoreOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
	depthAttachment.initialLayout = VK_IMAGE_LAYOUT_UNDEFINED;
	depthAttachment.finalLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;

	// ...略
}
```

`finalLayout`を`VK_IMAGE_LAYOUT_PRESENT_SRC_KHR`から`VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL`に変更したことに気づいたと思います。これはマルチサンプリングされたイメージが直接表示できないためです。

この要件はデプスバッファには適用されません。どこにも表示されないからです。

## リゾルブアタッチメント作成

新しいアタッチメントを１つだけ作成する必要があります。これはいわゆるリゾルブアタッチメントです。

```cpp
void HelloTriangleApplication::createRenderPass()
{
	//...略
	VkAttachmentDescription colorAttachmentResolve = {};
		colorAttachmentResolve.format = swapChainImageFormat;
		colorAttachmentResolve.samples = VK_SAMPLE_COUNT_1_BIT;
		colorAttachmentResolve.loadOp = VK_ATTACHMENT_LOAD_OP_DONT_CARE;
		colorAttachmentResolve.storeOp = VK_ATTACHMENT_STORE_OP_STORE;
		colorAttachmentResolve.stencilLoadOp = VK_ATTACHMENT_LOAD_OP_DONT_CARE;
		colorAttachmentResolve.stencilStoreOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
		colorAttachmentResolve.initialLayout = VK_IMAGE_LAYOUT_UNDEFINED;
		colorAttachmentResolve.finalLayout = VK_IMAGE_LAYOUT_PRESENT_SRC_KHR;
	// ...略
}
```

レンダーパスはマルチサンプリングされたカラーイメージを正規のアタッチメントに入れるよう指示されます。

リゾルブターゲットとしてカラーバッファを指し示す新しいアタッチメント参照を作成してください。

```cpp
void HelloTriangleApplication::createRenderPass()
{
	//...略
	VkAttachmentReference colorAttachmentResolveRef = {};
	colorAttachmentResolveRef.attachment = 2;
	colorAttachmentResolveRef.layout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL;
	// ...略
}
```

### サブパス修正

`pResolveAttachments`サブパス構造体メンバーを新しく作成したアタッチメントの参照を指すようにセットしてください

これはレンダーパスに画面へイメージをレンダリングさせるマルチサンプルリゾルブオペレーションを定義させます。

```cpp
void HelloTriangleApplication::createRenderPass()
{
	// ...略
	VkSubpassDescription subpass = {};
	subpass.pipelineBindPoint = VK_PIPELINE_BIND_POINT_GRAPHICS;
	subpass.colorAttachmentCount = 1;
	subpass.pColorAttachments = &colorAttachmentRef;
	subpass.pDepthStencilAttachment = &depthAttachmentRef;
	subpass.pResolveAttachments = &colorAttachmentResolveRef;
	// ...略
}
```
## レンダーパス修正

レンダーパス情報構造体を新しいカラーアタッチメントを用いて更新します。

```cpp
void HelloTriangleApplication::createRenderPass()
{
	//...略
	std::array<VkAttachmentDescription, 3> attachments = { colorAttachment, depthAttachment, colorAttachmentResolve };
	//...略
}
```

レンダーパスを配置することで、`createFraneBuffers`を修正し、新しいイメージビューをリストに追加します。

```cpp
// フレームバッファ作成
 void HelloTriangleApplication::createFramebuffers()
{
	swapChainFramebuffers.resize(swapChainImageViews.size());

	for (size_t i = 0; i < swapChainImageViews.size(); i++) {
		std::array<VkImageView, 3> attachments = {
			colorImageView,
			depthImageView,
			swapChainImageViews[i]
		};
	}
}
```

## グラフィックスパイプライン修正

新しく作成したパイプラインに複数のサンプリングを使うことを通知するよう`createGraphicsPipeline`を修正します。

```cpp
// グラフィックスパイプライン作成
void HelloTriangleApplication::createGraphicsPipeline()
{
	// ...略
	// Multisampling
	VkPipelineMultisampleStateCreateInfo multisampling = {};
	multisampling.sType = VK_STRUCTURE_TYPE_PIPELINE_MULTISAMPLE_STATE_CREATE_INFO;
	multisampling.sampleShadingEnable = VK_FALSE;
	multisampling.rasterizationSamples = msaaSamples;	// 修正
	multisampling.minSampleShading = 1.0f;	// Optional
	multisampling.pSampleMask = nullptr;	// Optional
	multisampling.alphaToCoverageEnable = VK_FALSE;	//Optional
	multisampling.alphaToOneEnable = VK_FALSE;	// Optional
	// ...略
}
```

# 結果確認

プログラムを実行して結果を確認してください

[![Image from Gyazo](https://i.gyazo.com/72d3322937e3b42fa46bf646d6a985d1.png)](https://gyazo.com/72d3322937e3b42fa46bf646d6a985d1)

ミップマップと同じように、一見すると違いがわからないかもしれません。
近くで見ると、屋根のエッジの部分がジャギっていないのに気づくと思います。また、マルチサンプルなしと比較してイメージ全体がややスムーズに見えます。

[![Image from Gyazo](https://i.gyazo.com/b19129f4600d59027eb804efac115ca3.png)](https://gyazo.com/b19129f4600d59027eb804efac115ca3)  
※[Multisampling - Vulkan Tutorial](https://vulkan-tutorial.com/Multisampling)より

違いはエッジの部分に近づくとさらにわかります

[![Image from Gyazo](https://i.gyazo.com/7a61615311706aa1f7f58e28e34ae7fa.png)](https://gyazo.com/7a61615311706aa1f7f58e28e34ae7fa)  
※[Multisampling - Vulkan Tutorial](https://vulkan-tutorial.com/Multisampling)より

# Quality improvements

現在のMSAA実装には厳格な制限があります。それはより詳細なシーンでのイメージ出力で問題になるかもしれません。

例えば、現在はシェーダーエイリアシングによる潜在的な問題を解決していません。すなわち、MSAAはジオメトリのエッジをなめらかにするのみで、内部のフィルタリングを行っていません。これにより画面になめらかなポリゴンがレンダリングされる状況が起こる可能性がありますが、適用されたテクスチャは、ハイコントラストのカラーを含む場合、エイリアスが発生します。

この問題に対するアプローチの１つは[Sample Shading](https://www.khronos.org/registry/vulkan/specs/1.0/html/vkspec.html#primsrast-sampleshading)を有効にすることです。これはイメージ品質を更に向上させます。しかし、パフォーマンスコストが増加します。

```cpp
void HelloTriangleApplication::createLogicalDevice()
{
	// ...略
	// SampleShading有効化
	deviceFeatures.sampleRateShading = VK_TRUE;
	// ...略
}

// グラフィックスパイプライン作成
void HelloTriangleApplication::createGraphicsPipeline()
{
	// ...略
	// Multisampling
	VkPipelineMultisampleStateCreateInfo multisampling = {};
	multisampling.sType = VK_STRUCTURE_TYPE_PIPELINE_MULTISAMPLE_STATE_CREATE_INFO;
	multisampling.sampleShadingEnable = VK_TRUE;	// 修正
	multisampling.rasterizationSamples = msaaSamples;
	multisampling.minSampleShading = .2f;	// 修正
	multisampling.pSampleMask = nullptr;	// Optional
	multisampling.alphaToCoverageEnable = VK_FALSE;	//Optional
	multisampling.alphaToOneEnable = VK_FALSE;	// Optional
	// ...略
}
```

この例では、サンプルシェーディングを無効にしましたが、特定のシナリオでは品質の改善が顕著になる場合があります。

[![Image from Gyazo](https://i.gyazo.com/6d999505f2e44280113291b2b7f80326.png)](https://gyazo.com/6d999505f2e44280113291b2b7f80326)  
※[Multisampling - Vulkan Tutorial](https://vulkan-tutorial.com/Multisampling)より

# Conclusion

ここまで来るのにたくさんの作業が必要でした。しかし、いまついにVulkanプログラムの基礎を身に着けました。Vulkanの基本原理の知見は十分にし、より多くの機能の探索に行くべきです。

- Push constants
- Instanced rendering
- Dynamic uniforms
- Separate images and sampler descriptors
- Pipeline cache
- Multi-threaded command buffer generation
- Multiple subpasses
- Compute shaders

現在のプログラムは多くの手法に拡張することが可能です。たとえば、Blinn-Phong ライティング、ポストプロセッシングエフェクト、シャドウマッピングなどです。これらのエフェクトの作業を別のAPIチュートリアルから学ぶことが可能です。

Vulkanの明示性に関わらず、多くの概念が同じように機能するためです。
