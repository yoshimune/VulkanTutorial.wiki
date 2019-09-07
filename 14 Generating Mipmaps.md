# Summary

プログラムは3Dモデルをロードしてレンダリングできるようになりました。もうひとつ機能を追加します。ミップマップ生成です。ミップマップはゲームやレンダリングソフトウェアに広く使われます。Vulkanはそれらの作成方法を完全にコントロールできます。

## Mipmap

ミップマップは小さくなるように事前計算された画像です。それぞれの新しいイメージは幅と高さが半分になっています。ミップマップはLevel of Detail(または LOD)の形式として使用されます。これはカメラから遠いものは小さいミップマップイメージからテクスチャサンプリングします。小さいイメージはレンダリングスピードを加速し、[モアレ](https://en.wikipedia.org/wiki/Moir%C3%A9_pattern)といった現象を回避します。

ミップマップは以下のようなものです

[![Image from Gyazo](https://i.gyazo.com/75caff7a82d0320ff47873afeb210556.png)](https://gyazo.com/75caff7a82d0320ff47873afeb210556)  
※[Generating Mipmaps - VulkanTutorial](https://vulkan-tutorial.com/en/Generating_Mipmaps)より

# Image creation

Vulkanでは、それぞれのミップイメージは[`VkImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImage.html)の異なるミップレベルに格納されています。  
ミップレベル0はオリジナルの画像です。レベル0以上のミップレベルは一般的にミップチェインとして参照されます。

ミップレベルの数は[`VkImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImage.html)が作成された時に指定されます。今まで、この値は常に0を使っていました。イメージの次元数からミップレベル数を計算する必要があります。

## ミップレベル設定

最初に、ミップレベルを管理するクラスメンバーを追加します。

```cpp
uint32_t mipLevels;
```

### ミップレベル数の算出

`mipLevels`の最大値は`createTextureImage`内でテクスチャロードする際に見つけることが可能です。

```cpp
// テクスチャイメージ作成
void HelloTriangleApplication::createTextureImage()
{
	// イメージファイル読み込み
	int texWidth, texHeight, texChannels;
	stbi_uc* pixels = stbi_load(TEXTURE_PATH.c_str(), &texWidth, &texHeight, &texChannels, STBI_rgb_alpha);
	VkDeviceSize imageSize = texWidth * texHeight * 4;
	mipLevels = static_cast<uint32_t>(std::floor(std::log2(std::max(texWidth, texHeight)))) + 1;
	//...略
}
```

`static_cast<uint32_t>(std::floor(std::log2(std::max(texWidth, texHeight)))) + 1`はミップチェインのレベルの数を計算しています。

`max`関数は最大次元数を選択します。  
`log2`関数は、次元が何回2で除算できるかを計算します。  
`floor`関数は最大の次元数が2の累乗でない場合を扱います。  
`1`はオリジナルイメージがミップレベルを持っているので追加します

例えば、長編が512pxのテクスチャの場合、以下のように0から9までのミップレベルを持つことができます

- Level0：512
- Level1：256
- Level2：128
- Level3：64
- Level4：32
- Level5：16
- Level6：8
- Level7：4
- Level8：2
- Level9：1

## ミップレベル指定

`createImage`、`createImageView`と`transitionImageLayout`
関数を変更して、ミップレベル数を指定できるようにします。

それぞれの関数に`mipLevels`パラメータを追加してください。

```cpp
// イメージ作成
void HelloTriangleApplication::createImage(
	uint32_t width,
	uint32_t height,
	uint32_t mipLevels,
	VkFormat format,
	VkImageTiling tiling,
	VkImageUsageFlags usage,
	VkMemoryPropertyFlags properties,
	VkImage& image,
	VkDeviceMemory& imageMemory)
{
	// イメージ情報設定
	// ...略
	imageInfo.mipLevels = mipLevels;
	// ...略
}
```

```cpp
// イメージビュー作成
VkImageView HelloTriangleApplication::createImageView(VkImage image, VkFormat format, VkImageAspectFlags aspectFlags)
{
	// ...略
	viewInfo.subresourceRange.levelCount = mipLevels;
	// ...略
}
```

```cpp
// イメージレイアウト遷移
void HelloTriangleApplication::transitionImageLayout(
	VkImage image,
	VkFormat format,
	VkImageLayout oldLayout,
	VkImageLayout newLayout,
	uint32_t mipLevels)
{
	// ...略
	barrier.subresourceRange.levelCount = mipLevels;
	// ...略
}
```

また、すべての呼び出しを更新します。

# Genearating Mipmaps

オリジナルイメージからそれぞれのミップレベルの画像を生成し、メモリに格納するようにします。

## ミップマップ生成フロー

まずはこれまで通りにテクスチャイメージをセットアップします。その後、テクスチャイメージオブジェクト(`textureImage`)にオリジナルイメージを基にしたミップマップイメージを積み上げていきます。

積み上げる方法は、同一イメージ内の異なるミップレベルへ、縮小したイメージを転送するということを繰り返します。

画像縮小操作には[`vkCmdBlitImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBlitImage.html)コマンドを使用します。このコマンドはコピー、スケーリング、フィルタリング処理を実行します。これを複数回呼出し、データをそれぞれのテクスチャイメージのレベルに転送します。

## テクスチャイメージ作成処理修正

[`vkCmdBlitImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBlitImage.html)は転送オペレーションとして考えられています。よって、Vulkanにテクスチャイメージを転送元と転送先として使用することを知らせる必要があります。

`createTextureImage`関数内で`VK_IMAGE_USAGE_TRANSFER_SRC_BIT`をテクスチャイメージの使用フラグに追加してください

```cpp

// テクスチャイメージ作成
void HelloTriangleApplication::createTextureImage()
{
	//...略
	// イメージを作成
	createImage(
		texWidth,
		texHeight,
		1,
		VK_FORMAT_R8G8B8A8_UNORM,
		VK_IMAGE_TILING_OPTIMAL,
		VK_IMAGE_USAGE_TRANSFER_SRC_BIT | VK_IMAGE_USAGE_TRANSFER_DST_BIT | VK_IMAGE_USAGE_SAMPLED_BIT,
		VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT,
		textureImage,
		textureImageMemory);
	//...略
}
```

## イメージレイアウト遷移処理修正

[`vkCmdBlitImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBlitImage.html)は、処理を行うイメージレイアウトに依存します。

すべてのイメージを`VK_IMAGE_LAYOUT_GENERAL`に遷移させることができますが、これは遅いです。最適なパフォーマンスのため、遷移元イメージは`VK_IMAGE_LAYOUT_TRANSFER_SRC_OPTIMAL`内にあるべきで、遷移先イメージは`VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL`内にあるべきです。

Vulkanはイメージのそれぞれのミップレベルを個別に遷移できます。それぞれのビット遷移は、同時に2つのミップレベルのみ扱います。よって、ビット遷移コマンド間の最適なレイアウトのそれぞれのレベルを遷移できます

`transitionImageLayout()`はイメージ全体でのレイアウト遷移のみを処理します。よって、異なるミップレベル間の遷移を行えるように修正します

まず`createTextureImage`内の現在の`VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL`への遷移を削除します

```cpp
// テクスチャイメージ作成
void HelloTriangleApplication::createTextureImage()
{
	// ...略
	/*transitionImageLayout(
		textureImage,
		VK_FORMAT_R8G8B8A8_UNORM,
		VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL,
		VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL,
		mipLevels
	);*/
	// ...略
}
```

これによりテクスチャイメージの各レベルが`VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL`に残ります。

それぞれのレベルは、ビット移行コマンドが読み込み完了した後に`VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL`に移行されます。

## ミップマップを生成する

ミップマップを生成する関数`generateMipmaps()`を書きます

```cpp
// ミップマップを生成する
void HelloTriangleApplication::generateMipmaps(
	VkImage image,
	uint32_t texWidth,
	uint32_t texHeight,
	uint32_t mipLevels)
{
	VkCommandBuffer commandBuffer = beginSingleTimeCommands();

	endSingleTimeCommands(commandBuffer);
}
```

### VkImageMemoryBarrier のベースを用意

レイアウト遷移は複数回行いますが、[`VkImageMemoryBarrier`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageMemoryBarrier.html)は再利用します。

`subresourceRange.miplevel`,`oldLayout`,`newLayout`,`srcAccessMask`,`dstAccessMask`はそれぞれのレイアウト遷移によって変更します。それ以外は共通です。

```cpp
// ミップマップを生成する
void HelloTriangleApplication::generateMipmaps(
	VkImage image,
	uint32_t texWidth,
	uint32_t texHeight,
	uint32_t mipLevels)
{
	VkCommandBuffer commandBuffer = beginSingleTimeCommands();

	VkImageMemoryBarrier barrier = {};
	barrier.sType = VK_STRUCTURE_TYPE_IMAGE_MEMORY_BARRIER;
	barrier.image = image;
	barrier.srcQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
	barrier.dstQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
	barrier.subresourceRange.aspectMask = VK_IMAGE_ASPECT_COLOR_BIT;
	barrier.subresourceRange.baseArrayLayer = 0;
	barrier.subresourceRange.layerCount = 1;
	barrier.subresourceRange.levelCount = 1;

	endSingleTimeCommands(commandBuffer);
}
```

### ミップレベル毎のループを作成

ミップレベル毎にレイアウト遷移とイメージ転送を繰り返します。そのためのループを用意します。

```cpp
// ミップマップを生成する
void HelloTriangleApplication::generateMipmaps(
	VkImage image,
	uint32_t texWidth,
	uint32_t texHeight,
	uint32_t mipLevels)
{
	VkCommandBuffer commandBuffer = beginSingleTimeCommands();

	//...略

	int32_t mipWidth = texWidth;
	int32_t mipHeight = texHeight;

	for (uint32_t i = 1; i < mipLevels; i++) {

	}

	endSingleTimeCommands(commandBuffer);
}
```

このループはそれぞれの[`VkCmdBlitImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBlitImage.html)コマンドを記録します。ループは`1`から始まり`0`でないことに注意してください。

#### VkCmdBlitImageコマンドのためのレイアウト遷移

[`VkCmdBlitImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBlitImage.html)コマンドを実行するためのレイアウト変更コマンドを記録します

ミップレベル`i-1`のイメージをレイアウト:`VK_IMAGE_LAYOUT_TRANSFER_SRC_OPTIMAL`へ移行します。

この遷移はミップレベル`i-1`が、事前のビット遷移コマンドか[`vkCmdCopyBufferToImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdCopyBufferToImage.html)から満たされるまで待ちます。現在のビット遷移コマンドはこの遷移を待機します。

```cpp
// ミップマップを生成する
void HelloTriangleApplication::generateMipmaps(
	VkImage image,
	uint32_t texWidth,
	uint32_t texHeight,
	uint32_t mipLevels)
{
	VkCommandBuffer commandBuffer = beginSingleTimeCommands();

	//...略

	int32_t mipWidth = texWidth;
	int32_t mipHeight = texHeight;

	for (uint32_t i = 1; i < mipLevels; i++) {
		barrier.subresourceRange.baseMipLevel = i - 1;
			barrier.oldLayout = VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL;
			barrier.newLayout = VK_IMAGE_LAYOUT_TRANSFER_SRC_OPTIMAL;
			barrier.srcAccessMask = VK_ACCESS_TRANSFER_WRITE_BIT;
			barrier.dstAccessMask = VK_ACCESS_TRANSFER_READ_BIT;

			vkCmdPipelineBarrier(
				commandBuffer,
				VK_PIPELINE_STAGE_TRANSFER_BIT,
				VK_PIPELINE_STAGE_TRANSFER_BIT,
				0,
				0, nullptr,
				0, nullptr,
				1, &barrier);
	}

	endSingleTimeCommands(commandBuffer);
}
```

#### VkCmdBlitImageコマンドを記録する

[`vkCmdBlitImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBlitImage.html)コマンドを記録します。このコマンドによってひとつ下のミップレベルのイメージが用意されます。

[`vkCmdBlitImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBlitImage.html)コマンドの詳細は[`VkImageBlit`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageBlit.html)構造体で記述されます

```cpp
// ミップマップを生成する
void HelloTriangleApplication::generateMipmaps(
	VkImage image,
	uint32_t texWidth,
	uint32_t texHeight,
	uint32_t mipLevels)
{
	VkCommandBuffer commandBuffer = beginSingleTimeCommands();

	//...略

	int32_t mipWidth = texWidth;
	int32_t mipHeight = texHeight;

	for (uint32_t i = 1; i < mipLevels; i++) {
		//...略

		VkImageBlit blit = {};
		blit.srcOffsets[0] = { 0,0,0 };
		blit.srcOffsets[1] = { mipWidth, mipHeight, 1 };
		blit.srcSubresource.aspectMask = VK_IMAGE_ASPECT_COLOR_BIT;
		blit.srcSubresource.mipLevel = i - 1;
		blit.srcSubresource.baseArrayLayer = 0;
		blit.srcSubresource.layerCount = 1;
		blit.dstOffsets[0] = { 0,0,0 };
		blit.dstOffsets[1] = {
			mipWidth > 1 ? mipWidth / 2 : 1,
			mipHeight > 1 ? mipHeight / 2 : 1,
			1 };
		blit.dstSubresource.aspectMask = VK_IMAGE_ASPECT_COLOR_BIT;
		blit.dstSubresource.mipLevel = i;
		blit.dstSubresource.baseArrayLayer = 0;
		blit.dstSubresource.layerCount = 1;

		vkCmdBlitImage(commandBuffer,
		image, VK_IMAGE_LAYOUT_TRANSFER_SRC_OPTIMAL,
		image, VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL,
		1, &blit,
		VK_FILTER_LINEAR);
	}

	endSingleTimeCommands(commandBuffer);
}
```

[`VkImageBlit`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageBlit.html)構造体のメンバー

- `blit.srcOffsets`
	- [`VkOffset3D`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkOffset3D.html)の配列です
	- データが転送される3D領域を指定します
	- `blit.srcOffsets`[0]のZ値は`1`にしておきます
		- 2Dイメージの深度値は`1`であるためです
- `blit.srcSubresource`
	- [`VkImageSubresourceLayers`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageSubresourceLayers.html)
	- 転送元のサブリソースを指定します
- `blit.dstOffsets`
	- [`VkOffset3D`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkOffset3D.html)の配列です
	- データ転送先の領域を指定します
	- `blit.srcOffsets`の半分のサイズを指定します
		- ひとつ下のミップレベルを表すため
	- `blit.dstOffsets`[0]のZ値は`1`にしておきます
		- 2Dイメージの深度値は`1`であるためです
- `blit.dstSubresource`
	- [`VkImageSubresourceLayers`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageSubresourceLayers.html)
	- 転送先のサブリソースを指定します


[`VkImageBlit`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageBlit.html)構造体のセットアップが完了したら[`vkCmdBlitImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBlitImage.html)関数をつかって転送コマンドを記録します。

転送コマンドの`srcImage`と`dstImage`パラメータは両者とも`textureImage`であることに注意してください。これは同じイメージの異なるミップレベル間での転送を行っているためです。

[`vkCmdBlitImage`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBlitImage.html)関数は転送元・転送先イメージのレイアウト指定も行います。

遷移元ミップレベルのイメージはレイアウト:`VK_IMAGE_LAYOUT_TRANSFER_SRC_OPTIMAL`になっています。
遷移先ミップレベルのイメージはレイアウト:`VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL`へ遷移します。

#### シェーダー読み込み用にレイアウト遷移させる

データ転送が終わったら、ミップレベル`i-1`のイメージのレイアウトを`VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL`に遷移させます。

この遷移は現在のビット遷移コマンドが完了するまで待機します。
全てのサンプリングオペレーションはこの遷移が完了するまで待機します。

```cpp
// ミップマップを生成する
void HelloTriangleApplication::generateMipmaps(
	VkImage image,
	uint32_t texWidth,
	uint32_t texHeight,
	uint32_t mipLevels)
{
	VkCommandBuffer commandBuffer = beginSingleTimeCommands();

	//...略

	int32_t mipWidth = texWidth;
	int32_t mipHeight = texHeight;

	for (uint32_t i = 1; i < mipLevels; i++) {

		//...略

		barrier.oldLayout = VK_IMAGE_LAYOUT_TRANSFER_SRC_OPTIMAL;
		barrier.newLayout = VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL;
		barrier.srcAccessMask = VK_ACCESS_TRANSFER_READ_BIT;
		barrier.dstAccessMask = VK_ACCESS_SHADER_READ_BIT;

		vkCmdPipelineBarrier(commandBuffer,
			VK_PIPELINE_STAGE_TRANSFER_BIT, VK_PIPELINE_STAGE_FRAGMENT_SHADER_BIT, 0,
			0, nullptr,
			0, nullptr,
			1, &barrier);
	}

	endSingleTimeCommands(commandBuffer);
}
```

#### ミップマップ解像度更新

ループの最後で、ミップマップレベルに合わせて解像度を更新します。

現在の寸法を2で割ります。縦横それぞれの寸歩を、除算するまえにチェックし、0にならないようにします。これは、イメージが正方形でないケースを想定しています。縦横どちらかの寸法は、もう一方の寸法が1になる前に1に到達するためです。この場合、その寸法は全てのレベルで1のままでなければなりません

```cpp
// ミップマップを生成する
void HelloTriangleApplication::generateMipmaps(
	VkImage image,
	uint32_t texWidth,
	uint32_t texHeight,
	uint32_t mipLevels)
{
	VkCommandBuffer commandBuffer = beginSingleTimeCommands();

	//...略

	int32_t mipWidth = texWidth;
	int32_t mipHeight = texHeight;

	for (uint32_t i = 1; i < mipLevels; i++) {

		//...略

		if (mipWidth > 1) mipWidth /= 2;
		if (mipHeight > 1) mipHeight /= 2;
	}

	endSingleTimeCommands(commandBuffer);
}
```

### 最後のミップレベルのレイアウト遷移

コマンドバッファが終わる前に、もう一つバイプラインバリアを挿入します。このバリアは最後のミップレベルイメージのレイアウト`VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL`から`VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL`へ遷移します。これはループでハンドルされません。最後のミップレベルは転送元となることはないからです。

```cpp
// ミップマップを生成する
void HelloTriangleApplication::generateMipmaps(
	VkImage image,
	uint32_t texWidth,
	uint32_t texHeight,
	uint32_t mipLevels)
{
	VkCommandBuffer commandBuffer = beginSingleTimeCommands();

	//...略

	int32_t mipWidth = texWidth;
	int32_t mipHeight = texHeight;

	for (uint32_t i = 1; i < mipLevels; i++) {

		//...略

	}

	barrier.subresourceRange.baseMipLevel = mipLevels - 1;
		barrier.oldLayout = VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL;
		barrier.newLayout = VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL;
		barrier.srcAccessMask = VK_ACCESS_TRANSFER_WRITE_BIT;
		barrier.dstAccessMask = VK_ACCESS_SHADER_READ_BIT;

		vkCmdPipelineBarrier(commandBuffer,
			VK_PIPELINE_STAGE_TRANSFER_BIT, VK_PIPELINE_STAGE_FRAGMENT_SHADER_BIT, 0,
			0, nullptr,
			0, nullptr,
			1, &barrier);

	endSingleTimeCommands(commandBuffer);
}
```

### generateMipmaps()呼び出し

`createTextureImage()`関数内に`generateMipmaps()`呼び出しを追加します。

```cpp
// テクスチャイメージ作成
void HelloTriangleApplication::createTextureImage()
{
	//...略

	/*transitionImageLayout(
		textureImage,
		VK_FORMAT_R8G8B8A8_UNORM,
		VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL,
		VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL,
		mipLevels
	);*/

	generateMipmaps(textureImage, texWidth, texHeight, mipLevels);

	vkDestroyBuffer(device, stagingBuffer, nullptr);
	vkFreeMemory(device, stagingBufferMemory, nullptr);
}
```

# Linear filtering support

`vkCmdBlitImage`のようなビルトイン関数を使ってすべてのミップレベルを生成するととても便利です。

しかし、残念ながら、全てのプラットフォームでサポートされているとは限りません。使用するテクスチャイメージフォーマットが線形フィルタリングをサポートしている必要があります。

## フォーマットチェック追加

テクスチャイメージフォーマットが線形フィルタリングをサポートしているかどうかを確認するには[`vkGetPhysicalDeviceFormatProperties`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkGetPhysicalDeviceFormatProperties.html)関数を使います。

`generateMipmaps()`関数にこのチェックを追加します。  
パラメータに[`VkFormat`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFormat.html)を追加し、で[`vkGetPhysicalDeviceFormatProperties`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkGetPhysicalDeviceFormatProperties.html)関数を使って[`VkFormatProperties`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFormatProperties.html)構造体を取得します。

[`VkFormatProperties`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFormatProperties.html)構造体は`linearTilingFeature`、`optimalTilingFeatures`、`bufferFeatures`という3つのフィールドを持っています。これは使用方法に応じてフォーマットの使用方法を記述します。

今回は最適なタイリングフォーマットのテクスチャイメージを作成します。よって、`optimalTilingFeatures`をチェックする必要があります。線形フィルタリング機能のサポートは`VK_FORMAT_FEATURE_SAMPLED_IMAGE_FILTER_LINEAR_BIT`でチェックすることができます。

チェック処理を通過できなかった場合はエラーをスローします。

```cpp
// ミップマップを生成する
void HelloTriangleApplication::generateMipmaps(
	VkImage image,
	VkFormat imageFormat,
	uint32_t texWidth,
	uint32_t texHeight,
	uint32_t mipLevels)
{
	// Check if image format supports linear blitting
	VkFormatProperties formatProperties;
	vkGetPhysicalDeviceFormatProperties(physicalDevice, imageFormat, &formatProperties);

	if (!(formatProperties.optimalTilingFeatures & VK_FORMAT_FEATURE_SAMPLED_IMAGE_FILTER_LINEAR_BIT)) {
		throw std::runtime_error("texture image format does not support linear blitting");
	}

	//...
}
```

`createTextureImage()`内の`generateMipmaps()`呼び出しも修正します。[`VkFormat`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFormat.html)として`VK_FORMAT_R8G8B8A8_UNORM`を指定します。

```cpp
// テクスチャイメージ作成
void HelloTriangleApplication::createTextureImage()
{
	//...略
		generateMipmaps(textureImage, VK_FORMAT_R8G8B8A8_UNORM, texWidth, texHeight, mipLevels);

		vkDestroyBuffer(device, stagingBuffer, nullptr);
		vkFreeMemory(device, stagingBufferMemory, nullptr);
}
```

## 補足

このケースでは2つの代替案があります。線形ビット遷移をサポートする一般的なテクスチャイメージフォーマットを検索する関数を実装できます。もしくは[stb_image_resize](https://github.com/nothings/stb/blob/master/stb_image_resize.h)のようなライブラリを使ってミップマップ生成をソフトウェア内で実装することができます。

どのみち、ランタイムでミップマップレベルを生成するのは一般的なプラクティスではないことに注意してください。たいていそれらは事前計算されテクスチャファイルに格納されています。ソフトウェア内でのリサイズ実装とファイルからの複数レベルのローディングは読者への課題として残されています。

# Sampler

ミップマップレベルが指定されている場合のサンプラの挙動を確認し、適切な設定を行います。

## サンプラ挙動確認

[`VkSampler`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkSampler.html)は、どのようにデータがレンダリング中に読み込まれるかを制御します。

Vulkanの[`VkSampler`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkSampler.html)は`minLod`、`maxLod`、`mipLodBias`と`mipmapMode`の指定が可能です。(LodはLevel of Detail)

テクスチャをサンプリングするとき、サンプラは以下の疑似コードのようにミップレベルを選択します

```cpp
lod = getLodLevelFromScreenSize(); //smaller when the object is close, may be negative
lod = clamp(lod + mipLodBias, minLod, maxLod);

level = clamp(floor(lod), 0, texture.mipLevels - 1);  //clamped to the number of mip levels in the texture

if (mipmapMode == VK_SAMPLER_MIPMAP_MODE_NEAREST) {
	color = sample(level);
} else {
	color = blend(sample(level), sample(level + 1));
}
```

もし`samplerInfo.mipmapMode`が`VK_SAMPLER_MIPMAP_MODE_NEAREST`であるなら、`lod`はサンプルするミップレベルを選択します。もしミップマップモードが`VK_SAMPLER_MIPMAP_MODE_LINEAR`であるなら、`lod`は2つのミップレベルを選択するのに使われ、サンプリングされます。これらのレベルはサンプリングされ結果は線形ブレンドになります。

サンプリングオペレーションは`lod`によって影響されます。

```cpp
if (lod <= 0) {
	color = readTexture(uv, magFilter);
} else {
	color = readTexture(uv, minFilter);
}
```

もしオブジェクトがカメラに近い場合、`magFilter`はフィルターとして使用されます。もしオブジェクトがカメラから遠い場合、`minFIlter`が使用されます。通常、`lod`は正の値です。また、カメラと近い場合は0となります。

`mipLodBias`は、通常使用するものより低い`lod`と`level`を使用するようVulkanに強制します。


## サンプラ設定

`createTextureSampler()`関数内のサンプラの設定を修正します。

ミップレベルの最大範囲を使用できるようにするには、`minLod`を0にセットし、`maxLod`をミップレベル数にセットします。

```cpp
void createTextureSampler() {
	//...略
	samplerInfo.mipmapMode = VK_SAMPLER_MIPMAP_MODE_LINEAR;
	samplerInfo.minLod = 0; // Optional
	samplerInfo.maxLod = static_cast<float>(mipLevels);
	samplerInfo.mipLodBias = 0; // Optional
	//...略
}
```

# 結果確認

プログラムを実行して結果を確認してください。

劇的な変化はありません。このシーンはサンプルであるためです。より注意深くみると微妙な違いがあります。

[![Image from Gyazo](https://i.gyazo.com/e6a8c36d936f985064da2b7403454cf6.png)](https://gyazo.com/e6a8c36d936f985064da2b7403454cf6)  
※[Generating Mipmaps - Vulkan Tutorial](https://vulkan-tutorial.com/Generating_Mipmaps)より

もっともわかりやすい違いは、標識に書かれていることです。ミップマップありの方は書かれていることがなめらかになっています。ミップマップなしの方は、際立ったエッジで書かれており、モアレによる隙間があります。

サンプラセッティングによって、その設定がミップマッピングにどのように影響するかを確認することができます。例えば、`minLod`を変えることによって、低いミップレベルを使わないように強制することができます。

```cpp
samplerInfo.minLod = static_cast<float>(mipLevels / 2);
```

これらの設定は以下のイメージのようになります

[![Image from Gyazo](https://i.gyazo.com/dd2141a00106bb3ea1347eba545510a2.png)](https://gyazo.com/dd2141a00106bb3ea1347eba545510a2)

これは、オブジェクトがカメラから遠いとき、ミップレベルが高くなるとどのような結果になるかを表しています。
