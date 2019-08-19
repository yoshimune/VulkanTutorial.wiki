# Summary
開発環境のセットアップを行います。

# 前提
開発環境セットアップの前に、OSなどの基本的な環境について確認します。

| 種別 | 使うもの         |
| ---- | ---------------- |
| OS   | Windows10        |
| IDE  | VisualStudio2017 |

# SDK、ライブラリの確認
使用するSDK及びライブラリを確認します

| 名前       | version    | 用途                          | 入手場所                             |
| ---------- | ---------- | ----------------------------- | ------------------------------------ |
| Vulkan SDK | 1.1.108.0  | VulkanのSDK。Vulkan開発に必要 | [LunarG](https://vulkan.lunarg.com/) |
| GLFW       | v3.3.0.1   | ウィンドウ作成のサポート      | Nugetパッケージ                      |
| GLM        | v0.9.9.500 | 線形代数ライブラリ            | Nugetパッケージ                      |

# 開発環境構築フロー
実際に開発環境の構築のフローを確認します。

## Visual Studio プロジェクトの作成

VisualStudioで新規プロジェクトを作成します  
VisualC++ → Windowsデスクトップ → Windowsデスクトップウィザード

[![Image from Gyazo](https://i.gyazo.com/a583e070bb2f5943a4b3fc18cc1255ba.png)](https://gyazo.com/a583e070bb2f5943a4b3fc18cc1255ba)

プロジェクト設定は下記のようにします。

[![Image from Gyazo](https://i.gyazo.com/d25e180c501ccd7f25e6458054cb9be7.png)](https://gyazo.com/d25e180c501ccd7f25e6458054cb9be7)


## Vulkan SDK のインストール
Vulkan SDKを入手します。Vulkan SDKにはヘッダー、standard validator layers、デバッグツール、Vulkan関数ローダーが含まれ地ます。ローダーはランタイムでドライバー内の関数をルックアップします。

SDKは[LunarG](https://vulkan.lunarg.com/sdk/home#windows)からダウンロードします。バージョンはこのチュートリアル作成時での最新版`1.1.108.0`を使用します。

[![Image from Gyazo](https://i.gyazo.com/a1e1021d8ebba72f8eff7609e20138bb.png)](https://gyazo.com/a1e1021d8ebba72f8eff7609e20138bb)

SDKインストール後最初にやることは、グラフィックスカードとドライバがVulkanをサポートしているか確認することです。VulkanSDKフォルダ配下の`Bin/vkcube.exe`を起動します

[![Image from Gyazo](https://i.gyazo.com/1bf5e270cd9c3438722f100f7071caf9.png)](https://gyazo.com/1bf5e270cd9c3438722f100f7071caf9)

また、VulkanSDKをインストールすると以下の環境変数が追加されます

- `VK_SDK_PATH`
- `VULKAN_SDK`

## GLFW
Vulkanは完全にプラットフォームから独立したAPIであるため、ウィンドウ作成やレンダリングイメージを表示する機能は無いです。  
そこで[GLFW libraly](http://www.glfw.org/)を使います。これはウィンドウの作成をサポートします。  
ウィンドウを作成するには他のライブラリもありますが([SDL](https://www.libsdl.org/)など）GLFWの利点はウィンドウを作成するだけではなくVulkanの他のプラットフォーム固有の機能も抽象化されていることです。

GLFWはNugetを使用してインストールします。  
VisualStudioのソリューションエクスプローラー内の[* 参照]を右クリックし、[* NuGetパッケージの管理]を選択します。

[![Image from Gyazo](https://i.gyazo.com/70d071cf8d0741bb126d0a53e43bba06.png)](https://gyazo.com/70d071cf8d0741bb126d0a53e43bba06)

次の手順でGLFWをインストールしてください
1. 参照タブを選択する
2. 検索窓に"GLFW"と入力
3. 検索結果から"glfw"を選択
4. インストールをクリック

[![Image from Gyazo](https://i.gyazo.com/d5c266b75cbdab20b17cd7374e35115c.png)](https://gyazo.com/d5c266b75cbdab20b17cd7374e35115c)

## GLM
Vulkanは独自の線形代数ライブラリを有していません。よって[GLM](http://glm.g-truc.net/)を使います。これはOpenGLなどに一般的に使用される線形代数ライブラリです。

GLFWと同様に、Nugetを用いてインストールします。

[![Image from Gyazo](https://i.gyazo.com/43b36771daece1b88796a8848d49ee25.png)](https://gyazo.com/43b36771daece1b88796a8848d49ee25)

## VisualStudio インクルード・ライブラリ・リンクの設定

### インクルードの設定
インクルードディレクトリの設定をします

1. プロジェクトのプロパティを開く
2. **VC++ ディレクトリ** を表示する
[![Image from Gyazo](https://i.gyazo.com/cba53269f3457c1d5be6b7131cd2db7c.png)](https://gyazo.com/cba53269f3457c1d5be6b7131cd2db7c)
3. **インクルードディレクトリ** の編集画面を開く
4. パスを追加する：`$(VK_SDK_PATH)\include`
[![Image from Gyazo](https://i.gyazo.com/2d93f14591ac3e2ba10943aada96da08.png)](https://gyazo.com/2d93f14591ac3e2ba10943aada96da08)

### ライブラリの設定
ライブラリディレクトリの設定を行います

1. プロジェクトのプロパティを開く
2. **VC++ ディレクトリ** を表示する
[![Image from Gyazo](https://i.gyazo.com/54290f39d4e5eea7a593971c4df5c65d.png)](https://gyazo.com/54290f39d4e5eea7a593971c4df5c65d)
3. ライブラリディレクトリ]の編集画面を開く
4. パスを追加する
  - x64の場合：`$(VK_SDK_PATH)\Lib`
  - x32の場合：`$(VK_SDK_PATH)\Lib32`
[![Image from Gyazo](https://i.gyazo.com/783349bb339df355f98260902b3d2687.png)](https://gyazo.com/783349bb339df355f98260902b3d2687)

### リンクの設定
リンクするライブラリ情報を追加します

1. プロジェクトのプロパティを開く
2. **リンカー > 入力** を表示する
3. **追加の依存ファイル** にライブラリの情報を追加する
  - `vulkan-1.lib`
[![Image from Gyazo](https://i.gyazo.com/9924c7ddfd48b9e4a5285813ee451f3c.png)](https://gyazo.com/9924c7ddfd48b9e4a5285813ee451f3c)

### 言語設定
言語設定を行います

1. プロジェクトのプロパティを開く
2. **C/C++ > 言語** を表示する
3. **C++ 言語標準** を **ISO C++17** にします
[![Image from Gyazo](https://i.gyazo.com/0b86a94e045457248fcffae4d6e2b26d.png)](https://gyazo.com/0b86a94e045457248fcffae4d6e2b26d)

## 動作確認
設定が正しくできているかどうかを確認します。以下の `main.cpp` を追加してください

```cpp
#define GLFW_INCLUDE_VULKAN
#include <GLFW/glfw3.h>

#define GLM_FORCE_RADIANS
#define GLM_FORCE_DEPTH_ZERO_TO_ONE
#include <glm/vec4.hpp>
#include <glm/mat4x4.hpp>

#include <iostream>

int main() {
  glfwInit();

 glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);
 GLFWwindow* window = glfwCreateWindow(800, 600, "Vulkan window", nullptr, nullptr);

 uint32_t extensionCount = 0;
 vkEnumerateInstanceExtensionProperties(nullptr, &extensionCount, nullptr);

 std::cout << extensionCount << " extensions supported" << std::endl;

 glm::mat4 matrix;
 glm::vec4 vec;
 auto test = matrix * vec;

 while(!glfwWindowShouldClose(window)) {
     glfwPollEvents();
 }

 glfwDestroyWindow(window);

 glfwTerminate();

 return 0;
}
```

Build & Runしてウィンドウがでるか確かめます

[![Image from Gyazo](https://i.gyazo.com/04da4b4670a213164ce13fa681dd1666.png)](https://gyazo.com/04da4b4670a213164ce13fa681dd1666)
