# Summary

# Origin of Vulkan
Vulkanの成り立ちを簡単に紹介します

初期のグラフィックスハードウェアでの処理はほとんど固定機能であり、証明・シェーディングなどの処理はGPU製造業者の責任で開発されました。初期のグラフィックスAPIもこの固定機能に対応した設計となっていました。

その後、プログラマブルな機能が追加されたり、モバイルGPUなどの新しいアーキテクチャの追加されたりしました。これらの変更は既存のAPIに統合される形でアップデートされましたが、次のような問題が発生するようになりました。

* 理想的な抽象化を少なくし、グラフィックスドライバー側でプログラマの意図を推し量るという結果になった
* アプリケーション開発者はまたベンダー間の矛盾（例えばシェーダーのためのシンタックスなど）について扱う必要があった
* マルチスレッドレンダリングができない

Vulkanは、これらの問題を解決するため、スクラッチで再構成されました。

* プログラマが意図した動作を明確に指定できるようにすることによってドライバーオーバーヘッドを削減しました
* コマンドの作成とサブミットをマルチスレッドで平行動作できるようにしました
* 単一のコンパイラによる標準化されたバイトコードに切り替えることで、シェーダー編集時の矛盾を低減させました
* グラフィックと計算機能を単一のAPIに統合することで、最新のグラフィックカードの汎用処理機能を認識しています

# What it takes to draw triangle
三角形を表示するまでの簡単なオーバービューを説明します

## Step1 instance and physical device selection
Vulkanアプリケーションは、[`VkInstance`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkInstance.html)を通したAPIセッティングからはじまります。インスタンスはアプリケーションといくつかのエクステンションの記述によって作成されます。  
インスタンスの作成後は、Vulkanにサポートしているハードウェアと一つ以上の[`VkPhysicalDevice`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPhysicalDevice.html)を選択することができます。求めるデバイスを選択するため、VRAMサイズやデバイス性能のようなプロパティを問い合わせることができます

## Step2 Logical device and queue families
使用するハードウェアを選択後、[`VkDevice`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkDevice.html)（論理デバイス）を作成する必要があります。これは、より明確に[`VkPhysicalDeviceFeatures`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPhysicalDeviceFeatures.html)記述します。（マルチビューポートや64bit浮動小数点数など）  
また、どのキューファミリーを使用したいかを指定する必要があります。ほとんどのVulkanを使用したオペレーション(ドローコマンドやメモリー管理など)は[`VkQueue`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkQueue.html)にこれらをサブミットすることにより非同期で実行されます。  
Queuesはキューファミリーより、それぞれのキューファミリーがキュー内の特定のオペレーションセットをサポートする場所にアロケーションされます。例えば、グラフィックス・コンピュート・メモリ転送でキューファミリを分割できます。  
キューファミリが有効であることはまた、物理デバイス選択時に要素を識別することに利用可能です。  
Vulkanをサポートしているデバイスは、いくつかのグラフィックス機能を提供できない可能性がありますが、今日のVulkanサポートしている全てのグラフィックカードでは、一般的に使いそうな全てのキュー操作をサポートします

## Step3 Window surface and swap
オフスクリーンレンダリング以外に興味がある場合は、レンダーイメージを表示するウィンドウを作る必要があります。（逆に言えば、オフスクリーンレンダリングで画像生成するだけならウィンドウは不要）  
ネイティブプラットフォームAPIかGLFWやSDLのようなライブラリでウィンドウを作成することができます。今回は[GLFW](https://www.glfw.org/)を使用します。詳しくは続きのチャプターで

実際にウィンドウへレンダリング結果を反映させるためには２つ以上のコンポーネントが必要です。ウィンドウサーフェイス[`VkSurfaceKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkSurfaceKHR.html)とスワップチェーン[`VkSwapchainKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCreateSwapchainKHR.html)です。
`KHR`とは、これらのオブジェクトはVulkanエクステンションの一部であるということを表しています。  
VulkanAPI自身は完全にプラットフォーム非依存です。それは、ウィンドウマネージャと相互作用する標準化されたWSI(Window System interface)エクステンションの使用が必要であることの理由です。  
サーフェイスはレンダリング結果をウィンドウへ反映させるクロスプラットフォーム抽象化であり、提供するネイティブウィンドウハンドル参照によって一般インスタンス化されます。  
たとえば、Windows上の`HWND`です。幸いなことに、GLFWライブラリはこれについてのプラットフォーム固有の詳細を扱うためのビルトイン関数を持っています。

スワップチェーンはレンダーターゲットのコレクションです。基本的な目的は、現在表示されているスクリーンイメージとは別の、レンダリング先イメージを確保することです。
これは完全なイメージのみが表示されることを確認するために重要です。  
毎時フレームに描画するたび、スワップチェーンにレンダリング先イメージを提供するように要請する必要があります。フレーム描画後、イメージはスワップチェーンに返却され、同時にスクリーンに表示されます。完成した画像をスクリーンへ描画するレンダーターゲットの数と条件は、presentモードに依存します。一般的なpresentモードはダブルバッファリング(vsync)とトリプルバッファリングです。  
スワップチェーンのチャプターで詳しく説明します。

いくつかのプラットフォームは、ウィンドウマネージャーなしに、[`VK_KHR_display`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VK_KHR_display.html)と[`VK_KHR_display_swapchain`](http://vulkan-spec-chunked.ahcox.com/apes05.html)エクステンションを通して直接ディスプレイにレンダリングできます。
これらは、スクリーン全体を提供するサーフェイスの作成とウィンドウマネージャーの実装を許可します。

## Step4 Image views and framebuffers
スワップチェーンが確保したイメージへ書き込みするには、[`VkImageView`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageView.html)と[`VkFramebuffer`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFramebuffer.html)内へラップする必要があります。  
イメージビューは使用されるイメージの特定の場所を参照します。フレームバッファはカラー・デプス・ステンシルを使用するイメージビューを参照します。  
様々なイメージがスワップチェーンに存在するため、先制的にそれぞれのイメージビューとフレームバッファの作成をし、描画時に正しいイメージの選択を行います。

## Step5 Render passes
Vulkan内のレンダーパスはレンダリング中に使用されるイメージタイプを記述します。
イメージタイプは、どのように使用されるか、どのように内容が扱われるかということを記述します。  
今回最初につくるトライアングル描画アプリケーションでは、カラーターゲットとして単一イメージを使用すること、描画実行の前に固定色でクリアすることをVulkanに伝えます。  
一方でレンダーパスはイメージ種別のみを記述します。[`VkFramebuffer`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFramebuffer.html)は実際に特定のイメージをこれらのスロットにバインドします。

## Step6 Graphics pipeline
Vulkanのグラフィックスパイプラインは[`vkPipeline`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPipeline.html)オブジェクト作成によってセットアップされます。
それは設定可能なグラフィックカードのステート（ビューポートサイズ、デプスバッファオペレーション、[`VkShaderModule`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkShaderModule.html)をつかったプログラマブルステートなど）を記述します。
[`VkShaderModule`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkShaderModule.html)オブジェクトはシェーダーバイトコードから作成されます。
ドライバーは、どのレンダーターゲットがパイプラインでつかわれるか、を知る必要があります。これはレンダーパスを参照して指定します。

既存のAPIと比較してVulkanの最も特徴的な機能のうちの一つは、ほとんど全てのグラフィックスパイプライン構成を事前に設定する必要があるということです。これは、別のシェーダーに変更したい、または頂点情報をちょっと変更したい場合、グラフィックスパイプラインを完全に再生成する必要があるということを意味します。これは多くの[`vkPipeline`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPipeline.html)オブジェクトを、レンダリングオペレーションに必要な分だけ事前に生成する必要があるということです。いくつかの基本的な構成のみ（ビューポートサイズとクリアカラーなど）であれば直接変更することが可能です。全てのステートはまた明確に記述される必要があります。デフォルトカラー、デフォルトブレンドステート、といったものはありません

この事前設定の利点は、事前コンパイルとジャストインタイムコンパイルと同等の作業を行っているため、ドライバー最適化の機会が増え、ランタイムパフォーマンスが予測可能になることです。異なるグラフィックスパイプラインが非常に明確にされています。

## Step7 Command pools and command buffers
以前言及したように、実行するVulkan操作の多く（ドローイングなど）はキューにサブミットすることを必要とします。これらの操作は最初に[`VkCommandBuffer`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkCommandBuffer.html)内に記録される必要があります。これらのコマンドバッファは、特定のキューファミリに関連付けられた[`VkCommandPool`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkCommandPool.html)からアロケーションされます。  
単純な三角形を書くため、次のような操作をコマンドバッファへ記録する必要があります
- レンダーパス開始
- グラフィックスパイプラインのバインド
- ３つの頂点の描画
- レンダーパスの終了

フレームバッファ内のイメージはスワップチェーンが提供するイメージのどれかに依存するため、描画可能なイメージごとにコマンドバッファを記録し、描画時に正しいものを選択する必要があります。
代替案は毎フレーム記録し直すことです。これはあまり効率的ではありません。

## Step8 main loop
描画コマンドがコマンドバッファ内にラップされたとき、メインループはかなり簡単になっています。最初にイメージをスワップチェインから[`vkAcquireNextImageKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkAcquireNextImageInfoKHR.html)を用いて取得します。そのとき、イメージに適切なコマンドバッファを選択し、[`vkQueueSubmit`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkQueueSubmit.html)を用いて実行することができます。最後に、イメージをスクリーンに投影するため、[`vkQueuePresentKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkQueuePresentKHR.html)を用いてスワップチェーンに返します。

キューにサブミットされた操作は非同期で実行されます。よって、正しい実行順序を保証するため、セマフォのような同期オブジェクトを使用する必要があります。描画コマンドバッファの実行はイメージ取得の完了を待ってからセットアップしなくてはなりません。一方で、スクリーン読み込み中のイメージへのレンダリングが始まるかもしれません。[`vkQueuePresentKHR`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkQueuePresentKHR.html)呼び出しはレンダリングが終了するのを待つ必要があります。そのため、レンダリング完了後に合図する２つ目のセマフォを使用します。

# まとめ
最初の三角形を描画するためのフローを簡単に紹介しました。実際にはより多くのステップを含みます。頂点バッファのアロケーション、ユニフォームバッファの作成、テクスチャイメージのアップロードなどです。

最初は、頂点バッファを使用せず、vertex shaderに直接頂点情報をハードコーディングすることで描画を行っています。これは正統なやり方とは言えませんが、頂点バッファの管理にはコマンドバッファの知識が必要であり、説明が複雑になってしまうのを回避するため、いったんこの手法を用いています。

最初のトライアングルを描画するまでの過程を簡単にまとめます
- [`VkInstance`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkInstance.html)作成
- サポートしているグラフィックスカードを選択([`VkPhysicalDevice`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPhysicalDevice.html))
- 描画と表示のために[`VkDevice`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkDevice.html)と[`VkQueue`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkQueue.html)作成
- ウィンドウの作成、ウィンドウサーフェイスとスワップチェーンの作成
- スワップチェーンイメージを[`VkImageView`](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageView.html)内にラップ
- レンダーターゲットとusageを指定するレンダーパスを作成
- レンダーパスのためのフレームバッファを作成
- グラフィックスパイプラインをセットアップ
- 全ての利用可能なスワップチェーンイメージへのドローコマンドのコマンドバッファのアロケーションと記録
- 取得しているイメージによるバッファの描画、正しいドローコマンドバッファのサブミット、スワップチェーンにイメージを返す

多くのステップがあります。しかし、それぞれ独立したステップの目的を各チャプターで単純かつ明確にします。  
もし、各ステップとプログラム全体との関係について混乱した場合、チャプターを戻って参照することを推奨します。

# API concepts
VulkanAPIが低レベルにおいてどのように構造化されているかということを簡単に確認して、このチャプターを締めくくります。

## coding conventions
全てのVulkan関数、列挙型、構造体は`vulkan.h`で定義されています。これはLunarGによって開発された[Vulkan SDK](https://lunarg.com/vulkan-sdk/)に含まれています。

関数は`vk`というプレフィックスをもち、列挙型と構造体は`Vk`というプレフィックス、列挙値は`VK_`というプレフィックスをもちます。  
APIはパラメータとして関数へ渡すために構造体を大量に使用します。例えば、オブジェクト生成は一般的に次のような形になります

```cpp
VkXXXCreateInfo createInfo = {};
createInfo.sType = VK_STRUCTURE_TYPE_XXX_CREATE_INFO;
createInfo.pNext = nullptr;
createInfo.foo = ...;
createInfo.bar = ...;

VkXXX object;
if (vkCreateXXX(&createInfo, nullptr, &object) != VK_SUCCESS) {
   std::cerr << "failed to create object" << std::endl;
   return false;
}
```

多くのVulkan構造体は構造体の種別を明確に`sType`へ指定することを要求します。
`pNext`メンバーは拡張構造体を指すポインタであり、このチュートリアルでは常に`nullptr`を設定します。  
オブジェクトを作成または破棄する関数は`VkAllocationCallbacks`パラメータを持ちます。これはドライバメモリへのカスタムアロケータを使用することができます。このチュートリアルではこれもまた`nullptr`にします。  
ほとんど全ての関数は`VkResult`を返却します。これは`VK_SUCCESS`またはエラーコードを返却します。この使用では、それぞれの関数が返すエラーコードと、その意味を説明します。

## Validation layers
以前言及したように、Vulkanはハイパフォーマンスとドライバオーバヘッドが低くなるように設計されています。よって、デフォルト状態ではエラーチェックとデバッグ機能がとても制限されています。  
ドライバーはたいていエラーコードを返すかわりにクラッシュします。さらに悪いことに、あるグラフィックカードでは機能しても他のものでは完全に失敗するということが起こります。

Vulkanはvalidation layersとして知られている拡張チェック機能を使うことができます。Validation layersはAPIとグラフィックスドライバーの間に挿入し、関数パラメータやメモリ管理を追跡して問題を発見するといったことができるコードの断片です
この素晴らしい代物は開発中に有効にし、リリース時には完全に無効にして0オーバーヘッドにすることができます。自前のvalidation layersを書くこともできます。  
しかし、Vulkan SDKはこのチュートリアルで使用するvalidation layersのスタンダードセットを提供しています。また、レイヤーからデバッグメッセージを受け取るコールバック関数を登録する必要があります。

Vulkanは全ての操作を明確にしていることとvalidation layersは非常に広範にわたるため、スクリーンがブラックアウトしたときに原因を探すのがOpenGLやDirect3Dより簡単です。
