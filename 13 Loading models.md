# Summary

プログラムはいまテクスチャリングされた3Dメッシュをレンダリングする準備が出来ました。
しかし、現在の`vertices`内のジオメトリと`indices`配列はまだ面白くありません。

このチャプターではプログラムを拡張して頂点とインデックスを実際のモデルファイルから読み込み、グラフィックスカードに実際に処理させます。

# Library

[tinyobjloader](https://github.com/syoyo/tinyobjloader)ライブラリを、OBJから頂点とフェイスを読み込むために使用します。これは高速でかつ簡単に統合できます。なぜならこれは単一のファイルのライブラリだからです。

リポジトリに行き`tiny_obj_loader.h`ファイルをライブラリディレクトリにダウンロードしてください。`master`のバージョンを使用してください。

# Sample mesh

## サンプルモデル取得

今回表示するモデルは[Vulkan Tutorial](https://scrapbox.io/M-yoshimune-Study/Vulkan_Tutorial_Vol.13_Loading_models)から拝借しました。

- [chalet.obj](https://vulkan-tutorial.com/resources/chalet.obj.zip)
- [chalet.jpg](https://vulkan-tutorial.com/resources/chalet.jpg)
※[Loading models - Vulkan Tutorial](https://vulkan-tutorial.com/en/Loading_models)より

もちろん、他のOBJファイルでも構いません。その他のOBJファイルは[Sketchfab](https://sketchfab.com/)などから取得することができます。ライセンスには注意してください。


## モデルパス追加

モデルとテクスチャのパスを定数として用意します。

```cpp
const std::string MODEL_PATH = "model/chalet.obj";
const std::string TEXTURE_PATH = "textures/chalet.jpg";
```

`createTextureImage`を更新し、このパス変数を使います。

```cpp

// テクスチャイメージ作成
void HelloTriangleApplication::createTextureImage()
{
	//...略
	stbi_uc* pixels = stbi_load(TEXTURE_PATH.c_str(), &texWidth, &texHeight, &texChannels, STBI_rgb_alpha);
	//...略
}
```

# Loading vertices and indices


## 頂点・インデックスのコンテナ修正

頂点とインデックスをモデルファイルから読み込むようにします。よって、l`vertices`と`indices`配列を除去します。

また、クラスメンバーとしてconstでないコンテナに置き換えます。

インデックスタイプを`uint16_t`から`uint32_t`に変更します。これは65535以上の頂点を使えるようにするためです。

```cpp
std::vector<Vertex> vertices;
std::vector<uint32_t> indices;
VkBuffer vertexBuffer;
VkDeviceMemory vertexBufferMemory;
```

[`vkCmdBindIndexBuffer`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCmdBindIndexBuffer.html)パラメータを変更することを忘れないでください。

```cpp

// コマンドバッファ作成
void HelloTriangleApplication::createCommandBuffers()
{
	//...略
		vkCmdBindIndexBuffer(commandBuffers[i], indexBuffer, 0, VK_INDEX_TYPE_UINT32);
	//...略
}
```

## モデルデータの読み込み

tinyobjloaderライブラリを使ってモデルデータを読み込みます

tinyobjloaderライブラリはSTBライブラリと同じ方法でインクルードされます。`tiny_obj_loader.h`ファイルをインクルードし、同じソースファイルで`TINYOBJLOADER_IMPLEMENTATION`を定義して、関数本体をインクルードし、リンカーエラーを避けてください。

```cpp
#define TINYOBJLOADER_IMPLEMENTATION
#include "tiny_obj_loader.h"
```

このライブラリを使って、メッシュから頂点データとして`vertices`と`indices`コンテナを作成する関数`loadModel`を書きます。頂点とインデックスバッファが作成される前のどこかで呼び出します。

モデルはライブラリデータストラクチャの中に、`tinyobj::LoadObj`関数を呼ぶことによってロードされます

```cpp
void HelloTriangleApplication::initVulkan()
{
	// ...略
	loadModel();
	createVertexBuffer();
	createIndexBuffer();
	// ...略
}

// モデルロード
void HelloTriangleApplication::loadModel() {
	tinyobj::attrib_t attrib;
	std::vector<tinyobj::shape_t> shapes;
	std::vector<tinyobj::material_t> materials;
	std::string warn, err;

	if (!tinyobj::LoadObj(&attrib, &shapes, &materials, &warn, &err, MODEL_PATH.c_str())) {
		throw std::runtime_error(warn + err);
	}
}
```

### OBJデータの内容

OBJファイルは、位置、法線、テクスチャ、座標、フェイスから構成されます。フェイスはインデックスによる任意の頂点の集合です。それぞれの頂点は位置、法線、テクスチャ座標を参照します。

これは頂点全体だけでなくここの属性も再利用できます。

`attrib`コンテナは全ての位置、法線、テクスチャ座標を、`attrib.vertices`,`arrtib.normals`,`attrib.texcoords`というvectorに保持するコンテナです

`shapes`コンテナは全ての分割されたオブジェクトとフェイスを含みます。
それぞれのフェイスは頂点配列で構成され、それぞれの頂点は位置のインデックス、法線、テクスチャ座標属性で構成されます。OBJモデルはマテリアルとフェイス毎のテクスチャを定義することも出来ますが、ここでは使っていません。

`err`文字列はエラーを含み、`warn`文字列は警告を含みます。これらはファイルをロード中、マテリアル定義が見つからなかったときなどに発生します。ローディングは、`LoadObj`関数が`false`を返したときに実際にfailedにします。

前述したように、OBJのフェイスは、任意の数の頂点を含みます。一方、アプリケーションは三角形のみをレンダリングすることができます。幸いなことに、`LoadObj`は自動でそのようなフェイスを三角に変換するオプションパラメータを持っており、デフォルトで有効になっています。

三角形に変換する機能はすでにフェイス毎に3つの頂点があることを確認しています。

### シェイプごとに頂点情報を構成していく

シェイプ毎に頂点情報をダンプしていくループを作成します・

```cpp
// モデルロード
void HelloTriangleApplication::loadModel() {
	tinyobj::attrib_t attrib;
	std::vector<tinyobj::shape_t> shapes;
	std::vector<tinyobj::material_t> materials;
	std::string warn, err;

	if (!tinyobj::LoadObj(&attrib, &shapes, &materials, &warn, &err, MODEL_PATH.c_str())) {
		throw std::runtime_error(warn + err);
	}

	for (const auto& shape : shapes) {
		for (const auto& index : shape.mesh.indices) {
			Vertex vertex = {};

			vertex.pos = {
				attrib.vertices[3 * index.vertex_index + 0],
				attrib.vertices[3 * index.vertex_index + 1],
				attrib.vertices[3 * index.vertex_index + 2]
			};

			vertex.texCoord = {
				attrib.texcoords[2 * index.texcoord_index + 0],
				attrib.texcoords[2 * index.texcoord_index + 1]
			};

			vertex.color = { 1.0f, 1.0f, 1.0f };

			vertices.push_back(vertex);
			indices.push_back(static_cast<uint32_t>(indices.size()));
		}
	}
}
```

#### 頂点属性

`attrib.vertices`配列は`glm::vec3`のようなタイプでなく`float`値の配列です。よってインデックスに`3`を乗算します。同様に、2つのテクスチャ座標コンポーネントにも行います。

`0`、`1`、`2`のオフセットはX,Y,Xコンポーネント、またはU,Vコンポーネントにアクセスするために使われます。

#### インデックス

シンプルさのため、全ての頂点がユニークであることを想定します。したがってインデックスは単純なオートインクリメントをします。

`index`変数は`tinyobj::index_t`タイプです。これは`vertex_index`、`normal_index`、`texcoord_index`メンバーを持ちます。これらのインデックスは`attrib`配列内の実際の頂点属性をルックアップするのに必要です

## 確認

最適化を有効にして(VisualSrtudioであれば`Release`モード、GCCであればコンパイラフラグに`-03`を指定)プログラムを実行してください。これは、モデルロードが非常に低速であるため必要です。

以下のようなものが表示されるはずです

[![Image from Gyazo](https://i.gyazo.com/c269bd9affdacc8808117112585e53cf.png)](https://gyazo.com/c269bd9affdacc8808117112585e53cf)

### テクスチャ座標修正

ジオメトリは正しく表示されましたが、テクスチャ座標が間違っています。

OBJフォーマットは、垂直座標が`0`がイメージの下の方になるような座標システムを採用しています。しかし、Vulkanでは上から下へ値が大きくなっています。`0`だと一番上になっていまいます。

テクスチャ座標の垂直コンポーネントを反転させてこの問題を解決します。

```cpp
vertex.texCoord = {
	attrib.texcoords[2 * index.texcoord_index + 0],
	1.0f - attrib.texcoords[2 * index.texcoord_index + 1]
};
```

プログラムを実行し、正しい見た目になっていることを確認してください。

[![Image from Gyazo](https://i.gyazo.com/09d23ee429b6d133822f876c347ff962.png)](https://gyazo.com/09d23ee429b6d133822f876c347ff962)

# Vertex deduplication

上記の実装では、インデックスを単純にオートインクリメントしたため、頂点の重複使用が頻繁に起こっています。

最適化のため、ユニークな頂点のみをキープし、頂点が来るたびインデックスバッファを用いて再利用します。

## 最適化実装

これを実装するため、`map`または`unorderd_map`を使用しユニークな頂点とそれぞれのインデックスのトラックをキープするようにします。

```cpp
// モデルロード
void HelloTriangleApplication::loadModel() {
	tinyobj::attrib_t attrib;
	std::vector<tinyobj::shape_t> shapes;
	std::vector<tinyobj::material_t> materials;
	std::string warn, err;

	if (!tinyobj::LoadObj(&attrib, &shapes, &materials, &warn, &err, MODEL_PATH.c_str())) {
		throw std::runtime_error(warn + err);
	}

	std::unordered_map<Vertex, uint32_t> uniqueVertices = {};

	for (const auto& shape : shapes) {
		for (const auto& index : shape.mesh.indices) {
			Vertex vertex = {};

			vertex.pos = {
				attrib.vertices[3 * index.vertex_index + 0],
				attrib.vertices[3 * index.vertex_index + 1],
				attrib.vertices[3 * index.vertex_index + 2]
			};

			vertex.texCoord = {
				attrib.texcoords[2 * index.texcoord_index + 0],
				1.0f - attrib.texcoords[2 * index.texcoord_index + 1]
			};

			vertex.color = { 1.0f, 1.0f, 1.0f };

			if (uniqueVertices.count(vertex) == 0) {
				uniqueVertices[vertex] = static_cast<uint32_t>(vertices.size());
				vertices.push_back(vertex);
			}

			indices.push_back(uniqueVertices[vertex]);
		}
	}
}
```

この時点ではコンパイルエラーになることに注意してください

OBJファイルから頂点を読み込んでいる全ての時間、頂点が以前のものと正確に同じ位置、テクスチャ座標であるかを確認します。もしそうでない場合、`vertices`に追加し、`uniqueVertices`コンテナ内のインデックスに格納します。その後、新しい頂点のインデックスを`indices`に追加します。もし正確に同じ頂点が前にあった場合、`uniqueVertices`内のインデックスをルックアップし、`indices`内のインデックスに格納します。

### ハッシュ値計算処理実装

プログラムはコンパイル失敗します。なぜなら、`Vertex`のようなユーザー定義構造体をハッシュテーブルのキーとして使用しているためです。これは同一テストとハッシュ値計算に使用されています。

前者は、`Vertex`構造体に`==`オペレータをオーバーライドすることによって簡単に実装できます。

```cpp
struct Vertex {
		glm::vec3 pos;
		glm::vec3 color;
		glm::vec2 texCoord;

		//...略
		bool operator==(const Vertex& other) const {
			return pos == other.pos && color == other.color && texCoord == other.texCoord;
		}
};
```

`Vertex`のハッシュ関数は、専門の`std::hash<T>`テンプレートの指定によって実装されます。
ハッシュ関数は複雑なトピックですが、[cpprefedence](https://en.cppreference.com/w/cpp/utility/hash)では、構造体のフィールドを組み合わせて適切な品質のハッシュ関数を作成するアプローチを推奨しています。

```cpp
#define GLM_ENABLE_EXPERIMENTAL
#include <glm/gtx/hash.hpp>

namespace std {
	template<> struct hash<HelloTriangleApplication::Vertex>
	{
		size_t operator()(HelloTriangleApplication::Vertex const& vertex) const {
			return ((hash<glm::vec3>()(vertex.pos) ^
				(hash<glm::vec3>()(vertex.color) << 1)) >> 1) ^
				(hash<glm::vec2>()(vertex.texCoord) << 1);
		}
	};
}
```

このコードは`Vertex`構造体の外部に配置してください。GLMタイプのハッシュ関数はヘッダ定義が必要です。

ハッシュ関数は`gtx`フォルダー内に定義されています。これはいまだ実験段階の拡張ということです。したがって、これを使うために`GLM_ENABLE_EXPERIMENTAL`を定義する必要があります。これの意味はAPIは新しいバージョンのGLMに変更できるということです。しかし、プラクティスではAPIは安定しています。

## 結果確認

プログラムを実行し、結果を確認してください。もし`vertices`サイズをチェックしたら、1500000から265645にシュリンクされていることに気がついたと思います。これはそれぞれの頂点が平均6個の三角形に再利用されているということです。これは確実にGPUメモリをセーブします。
