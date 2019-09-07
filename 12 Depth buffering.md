# Summary

これまで作業してきたジオメトリは3Dとして投影されています。しかし、まだ完全に平面です。このチャプターでは、Z軸を追加し、3Dメッシュの準備をします。この３番目の軸をつかって現在の正方形より奥にある正方形を配置します。

このチャプターでは次のフローでデプステストの有効性の確認、デプスイメージの作成、デプステストの有効化を行います

1. 複数のジオメトリを表示して表示順序と深度に関する問題点を確認します
2. デプスイメージの作成を行います。デプスイメージはデプステストに使用されます
3. レンダーパスを修正し、デプスアタッチメントを追加します。
4. デプスイメージをフレームバッファのデプスアタッチメントにバインドします
5. デプスイメージのクリアカラーを設定します
6. グラフィックスパイプラインを修正し、デプステストを有効にします
7. ウィンドウリサイズに合わせてデプスイメージのリサイズを行うようにします


# 3D geometry

表示するジオメトリの頂点を3次元座標で表すように修正します。

## Vertex修正

`Vertex`構造体の位置を表すメンバーを`glm::vec3`に修正し、奥行きを表せられるようにします。また、[`VkVertexInputAttributeDescription`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkVertexInputAttributeDescription.html)内の対応する`format`を更新します。

```cpp
struct Vertex {
		glm::vec3 pos;	//修正
		glm::vec3 color;
		glm::vec2 texCoord;

		static VkVertexInputBindingDescription getBindingDescription() {
			VkVertexInputBindingDescription bindingDescription = {};
			bindingDescription.binding = 0;
			bindingDescription.stride = sizeof(Vertex);
			bindingDescription.inputRate = VK_VERTEX_INPUT_RATE_VERTEX;
			return bindingDescription;
		}

		static std::array<VkVertexInputAttributeDescription, 3> getAttributeDescriptions() {
			std::array<VkVertexInputAttributeDescription, 3> attributeDescriptions = {};

			attributeDescriptions[0].binding = 0;
			attributeDescriptions[0].location = 0;
			attributeDescriptions[0].format = VK_FORMAT_R32G32B32_SFLOAT;	//修正
			attributeDescriptions[0].offset = offsetof(Vertex, pos);

			attributeDescriptions[1].binding = 0;
			attributeDescriptions[1].location = 1;
			attributeDescriptions[1].format = VK_FORMAT_R32G32B32_SFLOAT;
			attributeDescriptions[1].offset = offsetof(Vertex, color);

			attributeDescriptions[2].binding = 0;
			attributeDescriptions[2].location = 2;
			attributeDescriptions[2].format = VK_FORMAT_R32G32_SFLOAT;
			attributeDescriptions[2].offset = offsetof(Vertex, texCoord);

			return attributeDescriptions;
		}
	};
}
```

### 頂点情報を追加する

複数のジオメトリが表示されるように`vertices`コンテナと`indices`コンテナを修正します。  
以下の画像のような位置関係を実装してみます

[![Image from Gyazo](https://i.gyazo.com/2a171b28d815d6487cd7871a45fdceb2.png)](https://gyazo.com/2a171b28d815d6487cd7871a45fdceb2)  
※[Depth buffering - Vulkan Tutorial](https://vulkan-tutorial.com/en/Depth_buffering)より

`vertices`コンテナと`indices`コンテナを修正します。

```cpp
const std::vector<Vertex> vertices = {
	{{-0.5f, -0.5f, 0.0f}, {1.0f, 0.0f, 0.0f}, {1.0f, 0.0f}},
	{{0.5f, -0.5f, 0.0f}, {0.0f, 1.0f, 0.0f}, {0.0f, 0.0f}},
	{{0.5f, 0.5f, 0.0f}, {0.0f, 0.0f, 1.0f}, {0.0f, 1.0f}},
	{{-0.5f, 0.5f, 0.0f}, {1.0f, 1.0f, 1.0f}, {1.0f, 1.0f}},

	{{-0.5f, -0.5f, -0.5f}, {1.0f, 0.0f, 0.0f}, {1.0f, 0.0f}},
	{{0.5f, -0.5f, -0.5f}, {0.0f, 1.0f, 0.0f}, {0.0f, 0.0f}},
	{{0.5f, 0.5f, -0.5f}, {0.0f, 0.0f, 1.0f}, {0.0f, 1.0f}},
	{{-0.5f, 0.5f, -0.5f}, {1.0f, 1.0f, 1.0f}, {1.0f, 1.0f}}
};

const std::vector<uint16_t> indices = {
	0, 1, 2, 2, 3, 0,
	4, 5, 6, 6, 7, 4
};
```

## シェーダー修正

頂点シェーダーを更新し、3D座標の確保と更新を行います

```glsl
#version 450
#extension GL_ARB_separate_shader_objects : enable

layout(binding = 0) uniform UniformBufferObject {
	mat4 model;
	mat4 view;
	mat4 proj;
} ubo;

layout(location = 0) in vec3 inPosition; //修正
layout(location = 1) in vec3 inColor;
layout(location = 2) in vec2 inTexCoord;

layout(location = 0) out vec3 fragColor;
layout(location = 1) out vec2 fragTexCoord;

void main() {
	gl_Position = ubo.proj * ubo.view * ubo.model * vec4(inPosition, 1.0);　//修正
	fragColor = inColor;
	fragTexCoord = inTexCoord;
}
```

プログラムを実行し、エッシャーのイラストみたいになっているのを確認してください。

[![Image from Gyazo](https://i.gyazo.com/2f2d41964515a8ab518a890b07957ceb.png)](https://gyazo.com/2f2d41964515a8ab518a890b07957ceb)


## 描画順問題

問題は、下の正方形のフラグメントが上の正方形のフラグメントより上に書かれていることです。これは単純に下の正方形の方がインデックスが後になっているためです。この問題を解決するには次の２つの方法があります。

1. 全てのドローコールを深さ順に奥から全面に向けてソートする
2. デプスバッファによるデプステストを行う

最初の方法は一般的に半透明オブジェクトに用いられます。これは半透明の描画順依存は簡単に変更できないためです。しかし、深度によってフラグメントを並べる方法の問題はデプスバッファを使うより一般的に多くを解決します。

デプスバッファは全ての深度を格納する追加のアタッチメントです。ちょうどカラーアタッチメントが全ての場所のカラーを格納しているようなものです。いつでもラスタライザはフラグメントを提供します。デプステストは新しいフラグメントが前のものより近いかどうかをチェックします。もしそうでない場合、新しいフラグメントは破棄されます。デプステストに渡されるフラグメントは自身の深度をデプスバッファに書き込みます。

フラグメントシェーダーからのこの値は操ることが可能です。ちょうどカラー出力を操れるようにです。

# Depth image and view

デプスバッファを追加してデプステストを行い、正しい順序で描画が行われるように修正します

## 定義追加

GLMによって生成される透視投影行列はOpenGLの深度範囲`-1.0`から`1.0`をデフォルトで使用します。Vulkanの範囲である`0.0`から`1.0`をつかって構成したいので、`GLM_FORCE_DEPTH_ZERO_TO_ONE`定義を宣言します。

```cpp
#define GLM_FORCE_RADIANS
 #define GLM_FORCE_DEPTH_ZERO_TO_ONE
 #include <glm/glm.hpp>
 #include <glm/gtc/matrix_transform.hpp>
```

## デプスイメージ作成

デプスアタッチメントはカラーアタッチメントのようにイメージを基にしています。違いは、スワップチェーンは自動でデプスイメージを作成しないことです。今回１つのデプスイメージが必要です。一度に１つの描画処理が行われるからです。デプスイメージは３つのリソースを必要とします。イメージ、メモリ、イメージビューです。  
これらのオブジェクトを管理するクラスメンバーを追加します

```cpp
VkImage depthImage;
VkDeviceMemory depthImageMemory;
VkImageView depthImageView;
```

また、デプスイメージを作成する関数`createDepthResource()`を追加します。とりあえず中身のないスケルトンの状態で用意します。

```cpp
void HelloTriangleApplication::initVulkan()
{
	// ...略
	createCommandPool();
	createDepthResource();
	createTextureImage();
	// ...略
}

void HelloTriangleApplication::createDepthResource()
{

}
```

### デプスイメージ要件チェック

デプスイメージの大体の要件は次のとおりです

- 解像度
	- カラーアタッチメントと同じ解像度
	- スワップチェーンイメージから定義される
- 使用法(`usage`)
	- デプスアタッチメントとして適切なもの
	- 適切なタイリングとデバイスローカルメモリ
- フォーマット
	- デプスコンポーネントを持つ
	- 24bitが妥当な制度

#### フォーマット検索関数作成

上記の要件のうちフォーマットについて、グラフィックスカードがサポートしているフォーマットのなかから最適なものをピックアップする関数`findSupportedFormat()`を作成します

```cpp
VkFormat HelloTriangleApplication::findSupportedFormat(
	const std::vector<VkFormat>& candidates,
	VkImageTiling tiling,
	VkFormatFeatureFlags features)
{
	for (VkFormat format : candidates) {
		VkFormatProperties props;
		vkGetPhysicalDeviceFormatProperties(physicalDevice, format, &props);

			if (tiling == VK_IMAGE_TILING_LINEAR && (props.linearTilingFeatures & features) == features)
			{
				return format;
			}
			else if (tiling == VK_IMAGE_TILING_OPTIMAL && (props.optimalTilingFeatures & features) == features) {
				return format;
			}
	}

	throw std::runtime_error("failed to find supported format!");
}
```

まずサポートされているフォーマットを[`vkGetPhysicalDeviceFormatProperties`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkGetPhysicalDeviceFormatProperties.html)関数で取得します。

取得される[`VkFormatProperties`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFormatProperties.html)は３つのメンバーを持ちます。これらはいずれもサポートされているユースケース([`VkFormatFeatureFlagBits`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFormatFeatureFlagBits.html))を表しています

- `linearTilingFeatures`
	- `VK_IMAGE_TILING_LINEAR`タイリングで作成されたイメージのユースケース
- `optimalTilingFeatures`
	- `VK_IMAGE_TILING_OPTIMAL`タイリングで作成されたイメージのユースケース
- `bufferFeatures`
	- バッファによってサポートされるユースケース

今回の実装では最初の２つのみ言及しています。  
指定した`tiling`と`feature`が、取得した`props.linearTilingFeatures`または`props.optimalTilingFeatures`に適合している場合はそのフォーマットを返します

もし適合するフォーマットが見つからなかったらエラーを返します

#### デプスイメージフォーマット検索関数作成

上記の関数をつかってデプスイメージに適合するフォーマットを検索します。この処理のために`findDepthFormat`関数を追加します。

```cpp
VkFormat HelloTriangleApplication::findDepthFormat() {
	return findSupportedFormat(
		{VK_FORMAT_D32_SFLOAT, VK_FORMAT_D32_SFLOAT_S8_UINT, VK_FORMAT_D24_UNORM_S8_UINT},
		VK_IMAGE_TILING_OPTIMAL,
		VK_FORMAT_FEATURE_DEPTH_STENCIL_ATTACHMENT_BIT
	);
}
```

デプスイメージのフォーマット候補として`VK_FORMAT_D32_SFLOAT`、`VK_FORMAT_D32_SFLOAT_S8_UINT`、`VK_FORMAT_D24_UNORM_S8_UINT`を使います。

`tiling`には`VK_IMAGE_TILING_OPTIMAL`、`feature`には`VK_FORMAT_FEATURE_DEPTH_STENCIL_ATTACHMENT_BIT`を指定します。

#### ステンシルチェック

デプスイメージのフォーマット候補のうち、ステンシルを含むもの(`VK_FORMAT_D32_SFLOAT_S8_UINT`、`VK_FORMAT_D24_UNORM_S8_UINT`)と含まないもの(`VK_FORMAT_D32_SFLOAT`)があります。

今回ステンシルは使いませんが、これらのフォーマットのレイアウトを遷移させる時に考慮に入れる必要があります。

ステンシルコンポーネントを含むデプスフォーマットを選択するかどうかを通知するヘルパー関数を追加します。

```cpp
bool HelloTriangleApplication::hasStencilComponent(VkFormat format)
 {
 	return format == VK_FORMAT_D32_SFLOAT_S8_UINT || format == VK_FORMAT_D24_UNORM_S8_UINT;
 }
```

### デプスイメージ作成

`createDepthResource()`関数を修正し、デプスイメージを作成するようにします。

#### イメージ作成ヘルパー関数修正

１つだけ問題があります。イメージビュー作成ヘルパー関数`createImageView()`はサブリソースが常に`VK_IMAGE_ASPECT_COLOR_BIT`であることを前提にしています。しかし、デプスイメージビューは`VK_IMAGE_ASPECT_DEPTH_BIT`を使用します。

よって、このフィールドをパラメータに移動させ、呼び出し側から指定できるようにします。

```cpp
VkImageView HelloTriangleApplication::createImageView(VkImage image, VkFormat format, VkImageAspectFlags aspectFlags)
{
	VkImageViewCreateInfo viewInfo = {};
	viewInfo.sType = VK_STRUCTURE_TYPE_IMAGE_VIEW_CREATE_INFO;
	viewInfo.image = image;
	viewInfo.viewType = VK_IMAGE_VIEW_TYPE_2D;
	viewInfo.format = format;
	viewInfo.subresourceRange.aspectMask = aspectFlags;
	viewInfo.subresourceRange.baseMipLevel = 0;
	viewInfo.subresourceRange.levelCount = 1;
	viewInfo.subresourceRange.baseArrayLayer = 0;
	viewInfo.subresourceRange.layerCount = 1;

	VkImageView imageView;
	if (vkCreateImageView(device, &viewInfo, nullptr, &imageView) != VK_SUCCESS) {
		throw std::runtime_error("failed to create image view!");
	}

	return imageView;
}
```

`createImageView()`を呼び出している箇所も修正します。

#### デプスイメージ作成関数修正

`createDepthResource()`を修正します。

```cpp
void HelloTriangleApplication::createDepthResource()
{
	VkFormat depthFormat = findDepthFormat();

	createImage(
		swapChainExtent.width,
		swapChainExtent.height,
		depthFormat,
		VK_IMAGE_TILING_OPTIMAL,
		VK_IMAGE_USAGE_DEPTH_STENCIL_ATTACHMENT_BIT,
		VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT,
		depthImage,
		depthImageMemory);

	depthImageView = createImageView(depthImage, depthFormat, VK_IMAGE_ASPECT_DEPTH_BIT);

	transitionImageLayout(
		depthImage,
		depthFormat,
		VK_IMAGE_LAYOUT_UNDEFINED,
		VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL);
}
```

イメージの作成フローはテクスチャイメージの作成とほぼ同じフローです。

デプスイメージは、マップしたり別のイメージをコピーしたりする必要はありません。カラーアタッチメントのようにレンダーパス開始の時にクリアされるためです。

しかし、デプスアタッチメントの仕様に適したレイアウトに移行する必要があります。カラーアタッチメントのようにこれをレンダーパス内で行うことができます。しかし、ここではパイプラインバリアを使用することにしました。レイアウト変更は一度だけ行う必要があるためです。

未定義のレイアウトを初期レイアウトとして使用可能です。なぜなら、重要な既存のデプスイメージコンテンツが無いためです。

### イメージメモリバリア修正

`transitionImageLayout`内のいくつかのロジックを更新し、正しいサブリソースアスペクトを使うようにします。

```cpp
// イメージレイアウト遷移
void HelloTriangleApplication::transitionImageLayout(
	VkImage image,
	VkFormat format,
	VkImageLayout oldLayout,
	VkImageLayout newLayout)
{
	//... 略

	if (newLayout == VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL) {
		barrier.subresourceRange.aspectMask = VK_IMAGE_ASPECT_DEPTH_BIT;

		if (hasStencilComponent(format)) {
			barrier.subresourceRange.aspectMask |= VK_IMAGE_ASPECT_STENCIL_BIT;
		}
	}
	else {
		barrier.subresourceRange.aspectMask = VK_IMAGE_ASPECT_COLOR_BIT;
	}

	if (oldLayout == VK_IMAGE_LAYOUT_UNDEFINED && newLayout == VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL) {
		barrier.srcAccessMask = 0;
		barrier.dstAccessMask = VK_ACCESS_TRANSFER_WRITE_BIT;

		sourceStage = VK_PIPELINE_STAGE_TOP_OF_PIPE_BIT;
		destinationStage = VK_PIPELINE_STAGE_TRANSFER_BIT;
	}
	else if (oldLayout == VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL && newLayout == VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL) {
		barrier.srcAccessMask = VK_ACCESS_TRANSFER_WRITE_BIT;
		barrier.dstAccessMask = VK_ACCESS_SHADER_READ_BIT;

		sourceStage = VK_PIPELINE_STAGE_TRANSFER_BIT;
		destinationStage = VK_PIPELINE_STAGE_FRAGMENT_SHADER_BIT;
	}
	else if (oldLayout == VK_IMAGE_LAYOUT_UNDEFINED && newLayout == VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL) {
		barrier.srcAccessMask = 0;
		barrier.dstAccessMask = VK_ACCESS_DEPTH_STENCIL_ATTACHMENT_READ_BIT | VK_ACCESS_DEPTH_STENCIL_ATTACHMENT_WRITE_BIT;

		sourceStage = VK_PIPELINE_STAGE_TOP_OF_PIPE_BIT;
		destinationStage = VK_PIPELINE_STAGE_EARLY_FRAGMENT_TESTS_BIT;
	}
	else {
		throw std::invalid_argument("unsupported layout transition!");
	}

	vkCmdPipelineBarrier(
		commandBuffer,
		sourceStage,
		destinationStage,
		0,
		0, nullptr,
		0, nullptr,
		1, &barrier
	);
	endSingleTimeCommands(commandBuffer);
}
```

ステンシルコンポーネントを使用しませんが、デプスイメージのレイアウト遷移に含める必要があります。

最後に、正しいアクセスマスクとパイプラインステージを追加します。

デプスバッファは、フラグメントが表示されるかどうかを確認するデプステストを実行するために読み取られ、新しいフラグメントが描画される時に書き込まれます。読み込みは`VK_PIPELINE_STAGE_EARLY_FRAGMENT_TESTS_BIT`で起こり、書き込みは`VK_PIPELINE_STAGE_LATE_FRAGMENT_TESTS_BIT`で起こります。指定した処理にマッチする最もはやいパイプラインステージを取り上げるべきです。そうすることで、必要な時にデプスアタッチメントとして使用される準備が出来ています


# RenderPass

デプステストを行うために、レンダーパスの修正を行います。`createRenderPass`を修正して、デプスアタッチメントを追加します。

## デプスアタッチメント追加

最初にデプスアタッチメントを表す[`VkAttachmentDescription`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkAttachmentDescription.html)を指定します

```cpp
void HelloTriangleApplication::createRenderPass()
{
	//...略
	VkAttachmentDescription depthAttachment = {};
	depthAttachment.format = findDepthFormat();
	depthAttachment.samples = VK_SAMPLE_COUNT_1_BIT;
	depthAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
	depthAttachment.storeOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
	depthAttachment.stencilLoadOp = VK_ATTACHMENT_LOAD_OP_DONT_CARE;
	depthAttachment.stencilStoreOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
	depthAttachment.initialLayout = VK_IMAGE_LAYOUT_UNDEFINED;
	depthAttachment.finalLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;
	//...略
}
```

`format`はデプスイメージ自身と同じものにすべきです。この時、デプスデータ(`storeOp`)の格納については気にしなくでも良いです。なぜなら、それは描画が完了した後には使わないためです。これはさらなる最適化を行うことができるかもしれません。

カラーバッファのように、事前のデプス内容については気にしません。よって。`initialLayout`に`VK_IMAGE_LAYOUT_UNDEFINED`を使うことが出来ます。

## アタッチメント参照追加

最初(で最後の)サブパスのアタッチメントに参照を追加します。

```cpp
void HelloTriangleApplication::createRenderPass()
{
	//...略
	VkAttachmentReference depthAttachmentRef = {};
	depthAttachmentRef.attachment = 1;
	depthAttachmentRef.layout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;
	//...略
}
```

## サブパス修正

サブパスを修正してデプスアタッチメント参照を設定します。

```cpp
void HelloTriangleApplication::createRenderPass()
{
	//...略
	VkSubpassDescription subpass = {};
	subpass.pipelineBindPoint = VK_PIPELINE_BIND_POINT_GRAPHICS;
	subpass.colorAttachmentCount = 1;
	subpass.pColorAttachments = &colorAttachmentRef;
	subpass.pDepthStencilAttachment = &depthAttachmentRef;
	//...略
}
```

## レンダーパス作成情報更新

最後に、`VkRenderPassCreateInfo`構造体を更新し、両者のアタッチメントを参照するようにします。

```cpp

void HelloTriangleApplication::createRenderPass()
{
	//...略
	std::array<VkAttachmentDescription, 2> attachments = { colorAttachment, depthAttachment };

	VkRenderPassCreateInfo renderPassInfo = {};
	renderPassInfo.sType = VK_STRUCTURE_TYPE_RENDER_PASS_CREATE_INFO;
	renderPassInfo.attachmentCount = static_cast<uint32_t>(attachments.size());
	renderPassInfo.pAttachments = attachments.data();
	renderPassInfo.subpassCount = 1;
	renderPassInfo.pSubpasses = &subpass;
	renderPassInfo.dependencyCount = 1;
	renderPassInfo.pDependencies = &dependency;
	//...略
}
```

# Framebuffer

フレームバッファ作成を修正してデプスイメージをデプスアタッチメントにバインドします。

`createFramebuffers`に行き、デプスイメージビューを２番目のアタッチメントとして指定します。

```cpp
// フレームバッファ作成
void HelloTriangleApplication::createFramebuffers()
{
	swapChainFramebuffers.resize(swapChainImageViews.size());

	for (size_t i = 0; i < swapChainImageViews.size(); i++) {
		std::array<VkImageView, 2> attachments = {
			swapChainImageViews[i],
			depthImageView
		};

		VkFramebufferCreateInfo framebufferinfo = {};
		framebufferinfo.sType = VK_STRUCTURE_TYPE_FRAMEBUFFER_CREATE_INFO;
		framebufferinfo.renderPass = renderPass;
		framebufferinfo.attachmentCount = static_cast<uint32_t>(attachments.size());
		framebufferinfo.pAttachments = attachments.data();
		framebufferinfo.width = swapChainExtent.width;
		framebufferinfo.height = swapChainExtent.height;
		framebufferinfo.layers = 1;

		if (vkCreateFramebuffer(device, &framebufferinfo, nullptr, &swapChainFramebuffers[i]) != VK_SUCCESS) {
			throw std::runtime_error("failed to create framebuffer");
		}
	}
}
```

カラーアタッチメントは全てのスワップチェーンイメージ間でことなりますが、デプスイメージは同じものを使うことが出来ます。なぜなら、セマフォを通してサブパスは同じ時間に１つしか実行されないためです。

`createFramebuffers`呼出を移動してデプスイメージビューが実際に作成された後に呼び出されることを確認してください

```cpp
void HelloTriangleApplication::initVulkan()
{
	// ...略
	createCommandPool();
	createDepthResource();
	createFramebuffers();
	createTextureImage();
	//　...略
}
```

# Clear values

現在、`VK_ATTACHMENT_LOAD_OP_CLEAR`を用いた複数のアタッチメントを持っています。よって、複数のクリア値を指定しなくてはなりません。

`createCommandBuffers`に行き`VkClearValue`構造体の配列を作成してください。

```cpp
// コマンドバッファ作成
void HelloTriangleApplication::createCommandBuffers()
{
	//...略
	// クリアカラー定義
	std::array<VkClearValue, 2> clearValues = {};
	clearValues[0] = { 0.0f, 0.0f, 0.0f, 1.0f };
	clearValues[1] = { 1.0f, 0 };
	renderPassInfo.clearValueCount = static_cast<uint32_t>(clearValues.size());
	renderPassInfo.pClearValues = clearValues.data();
	//...略
}
```

Vulkanでは、デプスバッファの深度範囲は`0.0`から`1.0`です。`1.0`は遠い方で、`0.0`は近いほうです。デプスバッファのそれぞれのポイントの初期値は最も遠い`1.0`にすべきです。

`clearValues`の順はアタッチメントの順と同じにするということを注意してください。


# Depth and stencil state

デプステストをグラフィックスパイプラインで有効にします。

## デプステストの設定

デプステストの設定は[`VkPipelineDepthStencilStateCreateInfo`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPipelineDepthStencilStateCreateInfo.html)構造体を通して構成されます

`createGraphicsPipeline()`関数内に[`VkPipelineDepthStencilStateCreateInfo`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPipelineDepthStencilStateCreateInfo.html)構造体を新たに追加します。

また、追加した[`VkPipelineDepthStencilStateCreateInfo`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPipelineDepthStencilStateCreateInfo.html)を[`VkGraphicsPipelineCreateInfo.pDepthStencilState`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkGraphicsPipelineCreateInfo.html)に設定します

```cpp
void HelloTriangleApplication::createGraphicsPipeline()
{
	// ...略
	// DepthStencilState
	VkPipelineDepthStencilStateCreateInfo depthStencil = {};
	depthStencil.sType = VK_STRUCTURE_TYPE_PIPELINE_DEPTH_STENCIL_STATE_CREATE_INFO;
	depthStencil.depthTestEnable = VK_TRUE;
	depthStencil.depthWriteEnable = VK_TRUE;
	depthStencil.depthCompareOp = VK_COMPARE_OP_LESS;
	depthStencil.depthBoundsTestEnable = VK_FALSE;
	depthStencil.minDepthBounds = 0.0f;	// Optional
	depthStencil.maxDepthBounds = 1.0f;	// Optional

	// Rasterizer
	// ...略
	pipelineInfo.pDepthStencilState = &depthStencil;
	// ...略
}
```

[`VkPipelineDepthStencilStateCreateInfo`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPipelineDepthStencilStateCreateInfo.html)構造体のメンバー

- `depthStencil.depthTestEnable`
	- デプステストの有効/無効を指定します
- `depthStencil.depthWriteEnable`
	- デプス値の書き込みの有効/無効を指定します
- `depthStencil.depthCompareOp`
	- [`VkCompareOp`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkCompareOp.html)
	- デプス値の比較方法を指定します
	- `VK_COMPARE_OP_LESS`
		- 新しく書き込まれるフラグメントのデプス値が、既存のデプス値より小さい（カメラに近い）場合に、フラグメントの上書きが有効になります
- `depthStencil.depthBoundsTestEnable`
- `depthStencil.minDepthBounds`
- depthStencil.maxDepthBounds
	- [デプスバウンドテスト](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#fragops-dbt)に使用されます
	- 特定の深度範囲の場合にフラグメントを残すという挙動になります

### 動作確認

プログラムを開始して、ただじい表示順序でレンダリングされていることを確認します

[![Image from Gyazo](https://i.gyazo.com/f81b8e98b57582d4eab2fec0fe79e2b5.png)](https://gyazo.com/f81b8e98b57582d4eab2fec0fe79e2b5)


# Handling window resize

デプスバッファの解像度はウィンドウがリサイズされた時に、新しいカラーアタッチメントの解像度と適合させるべきです。`recreateSwapChain`関数を拡張してデプスリソースを再生成します。

```cpp
void HelloTriangleApplication::recreateSwapChain()
{
	int width = 0, height = 0;
	while (width == 0 || height == 0) {
		glfwGetFramebufferSize(window, &width, &height);
		glfwWaitEvents();
	}

	vkDeviceWaitIdle(device);

	cleanupSwapChain();

	createSwapChain();
	createImageViews();
	createRenderPass();
	createGraphicsPipeline();
	createDepthResource();
	createFramebuffers();
	createUniformBuffers();
	createDescriptorPool();
	createDescriptorSets();
	createCommandBuffers();
}
```

解放処理も`cleanupSwapChain()`関数で行います。

```cpp
void HelloTriangleApplication::cleanupSwapChain()
 {
 	vkDestroyImageView(device, depthImageView, nullptr);
 	vkDestroyImage(device, depthImage, nullptr);
 	vkFreeMemory(device, depthImageMemory, nullptr);

	// ...略
}
```
