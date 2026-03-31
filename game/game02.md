# Day 2 GPU レンダリングへの置き換え（SDL + Metal）

この教材では、Day 1 で作った最小ゲームループ（SDL による入力・時間管理・座標更新・2D 描画）を、**描画だけ Metal に差し替える**形で拡張します。SDL は引き続き「ウィンドウの生成」「イベント取得」「時間計測」を担い、**画面に“何をどう描くか”は GPU（Metal）** に任せます。Metal 側では、描画に必要なオブジェクト（デバイス・コマンドキュー・レイヤ・パイプライン・頂点バッファなど）を初期化し、**毎フレーム**「バックバッファの準備 → コマンドを詰める → 実行 → 表示」という流れを実現します。SDL が用意する `SDL_Metal_CreateView` と `SDL_Metal_GetLayer` を使うと、SDL のウィンドウに **CAMetalLayer** を背負ったビューを簡単にぶら下げられ、以後このレイヤを通じて GPU に描かせられます。SDL はこの用途のための薄いヘッダを提供しており、**“CAMetalLayer バックの NSView/UIView ハンドル”を返す API を持つ**点が押さえどころです。([GitLab][1])

---

## 1. Metal 用シェーダ（.metal）を用意する

まずは GPU が実行する**シェーダ**を書きます。ここでは最小構成として、頂点をそのまま画面へ投影する **頂点シェーダ**と、時間に応じて色が揺れる **フラグメントシェーダ**を用意します。Metal では `[[position]]` という意味属性を持つ値を**クリップ空間**の位置としてパイプラインへ渡し、以後のラスタライズと補間を経てフラグメント段で最終色を決めます。`MTLLibrary` から関数を取り出す命名規約に従い、ここでは `vs_main` / `fs_main` という関数名を使います（後段でプログラムから名前参照します）。シェーダ関数を「ライブラリ」から取り出して使うというのが Metal の基本形で、`MTLLibrary` には名前で関数を引くための API が提供されています。([Apple Developer][2])

```metal
// Basic.metal
#include <metal_stdlib>
using namespace metal;

struct VSIn  { float2 pos [[attribute(0)]]; };   // 頂点属性: 位置
struct VSOut { float4 position [[position]]; };  // クリップ空間の位置

vertex VSOut vs_main(VSIn in [[stage_in]]) {
    VSOut o;
    // ここでは CPU 側で NDC を用意しているので、そのまま [[position]] へ
    o.position = float4(in.pos, 0.0, 1.0);
    return o;
}

fragment float4 fs_main(VSOut in [[stage_in]],
                        constant float &timeSec [[buffer(0)]]) {
    // 時間に応じて色を 0..1 で揺らす
    float a = 0.5 + 0.5 * sin(timeSec * 2.0);
    float3 green = float3(0.0, 1.0, 0.0);
    float3 blue  = float3(0.0, 0.0, 1.0);
    float3 col   = mix(green, blue, a); // 緑↔青を線形補間
    return float4(col, 1.0);
}
```

このファイルは `metal` コンパイラでビルドし、**事前コンパイル済みライブラリ（.metallib）**にしておきます。プロジェクトの `build/` 配下に出力しておけば、実行時に `MTLDevice` からその URL を渡して `MTLLibrary` を生成し、関数オブジェクトを取り出せます。Apple は Metal のシェーダをビルドアーカイブとして配布・読み込みする方法を公式に案内しており、**事前コンパイル（プリコンパイル）**しておくのが一般的です。([Apple Developer][3])

---

## 2. C++（Objective-C++）側の準備：SDL と Metal の橋渡し

SDL のウィンドウに Metal を描かせるには、**CAMetalLayer** をぶら下げたビューを作り、そのレイヤから **描画先テクスチャ（drawable）**を毎フレーム受け取り、そこへ描きます。SDL は `SDL_Metal_CreateView` / `SDL_Metal_GetLayer` を提供していて、後者は**CAMetalLayer のポインタを返す**ため、そのまま Metal API で扱えます。高 DPI（Retina）環境では、論理座標（ポイント）と物理ピクセルが異なるため、**毎フレーム現在の drawable のピクセルサイズを問い合わせ**てレイヤの `drawableSize` を合わせるのが確実です（SDL は `SDL_Metal_GetDrawableSize` を用意）。SDL 自身も、DPI を直接信頼するより **“WindowSize と DrawableSize を比較してスケールを得よ”**と解説しています。([GitLab][1])

```cpp
// Metal 連携に必要な前方宣言（main.mm）
#include <SDL.h>
#include <SDL_metal.h>
#import <Metal/Metal.h>
#import <QuartzCore/CAMetalLayer.h>

struct MetalCtx {
  SDL_MetalView mview{};     // SDL が作る Metal 用の NSView/UIView ハンドル
  CAMetalLayer* layer{};     // 実際に描画先を管理する Core Animation のレイヤ
  id<MTLDevice> device{};    // 物理 GPU を表すデバイス
  id<MTLCommandQueue> queue{}; // コマンドバッファを発行するキュー
};
```

Metal の描画は**コマンドキュー**に**コマンドバッファ**を詰めて GPU へ流すモデルです。`MTLDevice` から `makeCommandQueue`（Obj-C の `newCommandQueue`）でキューを作り、**各フレームごとに**コマンドバッファ → レンダコマンドエンコーダ → ドロー呼び出し → コミット、という順で積み上げます。Apple の公式は「デバイスからコマンドキューを作って提出する」流れを基本として説明しています。([Apple Developer][4])

```cpp
// SDL のウィンドウに Metal レイヤを差し込み、デバイスとキューを準備
bool metalInit(SDL_Window* window, MetalCtx& M) {
  M.mview = SDL_Metal_CreateView(window);
  if (!M.mview) return false;

  // CAMetalLayer を SDL から取得し、GPU デバイスを紐づける
  M.layer  = (__bridge CAMetalLayer*)SDL_Metal_GetLayer(M.mview);
  M.device = MTLCreateSystemDefaultDevice();
  M.layer.device      = M.device;
  M.layer.pixelFormat = MTLPixelFormatBGRA8Unorm;

  // コマンドキューを 1 本用意（このキューへ各フレームの命令を流す）
  M.queue = [M.device newCommandQueue];
  return M.queue != nil;
}
```

ここで設定している `pixelFormat` は**バックバッファの色フォーマット**です。後述のレンダパイプラインにも**同じピクセルフォーマット**を指定する必要があり、レイヤとパイプラインの整合が取れていないと作成に失敗します。レイヤの `drawableSize` は **実ピクセル数**を表すので、高 DPI 環境では毎フレーム `SDL_Metal_GetDrawableSize` の結果を反映させるのが実戦的です。([Apple Developer][2])

---

## 3. 事前コンパイル済みシェーダ（.metallib）を読み込む

Metal の**関数名（`vs_main` / `fs_main`）でライブラリから取り出す**ため、まず `.metallib` を URL で開いて `MTLLibrary` を作ります。そのうえで `newFunctionWithName:` で各関数オブジェクトを得ます。Apple の `MTLLibrary` は**“名前で関数を取り出す”**API を持っており、ここで得た関数を**パイプライン記述子**に差し込みます。([Apple Developer][2])

```cpp
struct RendererMetal {
  id<MTLLibrary> lib{};
  id<MTLRenderPipelineState> pso{}; // “描画の設計図”をコンパイルしたもの

  bool init(const MetalCtx& M, NSURL* metallibURL) {
    NSError* err = nil;

    // .metallib からライブラリを生成し、名前で関数を取得
    lib = [M.device newLibraryWithURL:metallibURL error:&err];
    if (!lib) { NSLog(@"metallib load error: %@", err); return false; }

    id<MTLFunction> vs = [lib newFunctionWithName:@"vs_main"];
    id<MTLFunction> fs = [lib newFunctionWithName:@"fs_main"];
```

`newLibraryWithURL:` は**事前コンパイル済みのシェーダバイナリ**を読み込み、`MTLLibrary` オブジェクトとして使えるようにします。以後は関数を名前で取得でき、**パイプラインの“頂点関数／フラグメント関数”に差す**のが定石です。関数取得自体は `makeFunction(name:)` 相当の仕組みで、Apple のドキュメントでもライブラリ → 関数という二段階が前提になっています。([Apple Developer][2])

---

## 4. 頂点レイアウト（MTLVertexDescriptor）を定義する

頂点シェーダが `[[attribute(0)]]` として**float2 の位置**を受け取るので、CPU 側の頂点バッファの**並び**を Metal に教えます。`MTLVertexDescriptor` は**「各属性がどのバッファのどこから何バイトで来るか」**を表すメタデータで、属性側（`MTLVertexAttributeDescriptor`）と**バッファ側のレイアウト**（`MTLVertexBufferLayoutDescriptor`）を組み合わせます。ここでは buffer(0) に `float2` が**頂点ごとに 8 バイト刻み**で並ぶ、と宣言します。これを**パイプライン記述子**へ設定しておかないと、**「頂点関数に入力属性があるのに頂点ディスクリプタがない」**といった初期化エラーになります。([Apple Developer][5])

```cpp
    MTLVertexDescriptor* vd = [MTLVertexDescriptor vertexDescriptor];

    // attribute(0): bufferIndex 0 から float2（8バイト）として読む
    vd.attributes[0].format      = MTLVertexFormatFloat2;
    vd.attributes[0].offset      = 0;
    vd.attributes[0].bufferIndex = 0;

    // buffer(0) の頂点ステップは 8 バイト（float2）ごと
    vd.layouts[0].stride       = sizeof(float) * 2;
    vd.layouts[0].stepFunction = MTLVertexStepFunctionPerVertex;
    vd.layouts[0].stepRate     = 1;
```

ここで指定している **format / offset / bufferIndex / stride** の 4 点が最重要です。`format` は GPU がメモリから**どう解釈するか**（ここでは 32bit×2 の浮動小数）を表し、`offset` は**各頂点内の開始位置**、`bufferIndex` は**どのバッファスロットに束ねるか**、`stride` は**次の頂点までのバイト間隔**です。これと**頂点関数の引数宣言**（`[[attribute(0)]]`）が**一致**して初めて正しくデータが渡ります（不一致だとゴミ値になります）。([Apple Developer][5])

---

## 5. レンダパイプラインを作る

関数と頂点ディスクリプタが揃ったら、**レンダパイプライン記述子**に差し込み、`newRenderPipelineStateWithDescriptor:error:` で**パイプラインステート**にコンパイルします。レンダパイプラインは**「どの頂点関数／フラグメント関数を使い、どんなフォーマットのターゲットへ描くか」**を束ねたもので、レイヤの `pixelFormat` と**一致**させます。Apple の `MTLRenderPipelineDescriptor` はこのための標準コンテナで、**色アタッチメントのピクセルフォーマット**はここで指定します。([Apple Developer][2])

```cpp
    MTLRenderPipelineDescriptor* pdesc = [MTLRenderPipelineDescriptor new];
    pdesc.vertexFunction                = vs;
    pdesc.fragmentFunction              = fs;
    pdesc.vertexDescriptor              = vd;
    pdesc.colorAttachments[0].pixelFormat = M.layer.pixelFormat;

    id<MTLRenderPipelineState> state =
      [M.device newRenderPipelineStateWithDescriptor:pdesc error:&err];
    if (!state) { NSLog(@"pipeline error: %@", err); return false; }
    pso = state;
    return true;
  }
};
```

---

## 6. 頂点バッファを用意し、NDC 座標を書き込む

今回の頂点は**CPU 側**で「画面座標 → 正規化デバイス座標（NDC）」に変換してから GPU に渡しています。**NDC** は「画面中心を (0,0)、左下を (−1,−1)、右上を (1,1)」とする規格化空間で、頂点シェーダが `[[position]]` に **クリップ空間**座標を置くと、GPU のパイプラインが透視除算を経たのちこの NDC へ写像し、ラスタライズされます（Metal の変換パイプラインの詳細は Apple の 3D グラフィクス基礎資料が参考になります）。ここでは正方形を三角形 2 枚（6 頂点）に分解し、**画面中心 (px,py)** とピクセルサイズ (PW,PH) を NDC へ射影して書き込みます。([Apple Developer][6])

```cpp
// 6 頂点ぶんの float2（NDC）を書き込むバッファ
id<MTLBuffer> vbuf = [M.device newBufferWithLength: sizeof(float)*2*6
                                           options: MTLResourceStorageModeShared];

auto fillQuadNDC = [&](float cx, float cy, int PW, int PH, int W, int H){
  auto ndc = [&](float x, float y){
    // 画面座標 (0..W, 0..H) → NDC (-1..1, -1..1)
    float nx = (x / W) * 2.f - 1.f;
    float ny = 1.f - (y / H) * 2.f; // Metal の画面は上を小さく下を大きく扱うため反転
    return std::array<float,2>{nx, ny};
  };
  float x0 = cx - PW*0.5f, x1 = cx + PW*0.5f;
  float y0 = cy - PH*0.5f, y1 = cy + PH*0.5f;

  float* dst = (float*)[vbuf contents];
  auto w = [&](std::array<float,2> p){ *dst++ = p[0]; *dst++ = p[1]; };
  // 2 三角形で矩形を構成
  w(ndc(x0,y0)); w(ndc(x1,y0)); w(ndc(x1,y1));
  w(ndc(x0,y0)); w(ndc(x1,y1)); w(ndc(x0,y1));
};
```

`MTLResourceStorageModeShared` は CPU と GPU が**同じメモリ領域を共有**するストレージモードで、Apple 環境では**CPU が書いた内容をそのまま GPU が読める**ため、学習用の小さな頂点データには特に便利です（大きな転送や高頻度更新では別のモードやアップロード戦略が有利になることもあります）。Metal の**set\*Bytes** 系 API には**約 4KB の上限**があるため、動的更新する定数以外は**バッファオブジェクト**で渡すのが通例です。([Apple Developer][7])

---

## 7. メインループで「更新」と「描画」を行う

ここからは Day 1 と同様に、**1 ループ＝ 1 フレーム**の処理を書きます。SDL でイベントをすべて処理し、`SDL_GetTicks64` の差分から `dt` を求め、押下中のキーを `SDL_GetKeyboardState` でポーリングして速度ベクトルを作り、`px += vx * dt` のように位置を更新します。**描画に入る直前に**レイヤの `drawableSize` を最新の実ピクセル数へ合わせ、`fillQuadNDC` で頂点バッファを書き換えてから、`CAMetalLayer` から**今フレームの描画先**（`nextDrawable`）を取得します。描画先が取れたら、レンダパス記述子を組み立て、**コマンドバッファ → レンダコマンドエンコーダ**を開き、パイプラインと頂点バッファを束ねて**ドロー呼び出し**を行います。最後に `presentDrawable` と `commit` で**表示**と**送信**を完了します。レンダパスや `presentDrawable` の意味は Apple の公式資料が詳しいです。([Apple Developer][2])

```cpp
// （前段の SDL 初期化・MetalCtx/RendererMetal 初期化は省略）
//
// 毎フレームの更新と描画
int dw=0, dh=0;
SDL_Metal_GetDrawableSize(window, &dw, &dh);
M.layer.drawableSize = CGSizeMake(dw, dh);   // 実ピクセルに追随

fillQuadNDC(px, py, PW, PH, W, H);           // vbuf に 6 頂点を書き込む

id<CAMetalDrawable> drawable = [M.layer nextDrawable];
if (!drawable) continue;                     // 取得できなければスキップ

// バックバッファをクリアしてから描く
MTLRenderPassDescriptor* rp = [MTLRenderPassDescriptor renderPassDescriptor];
rp.colorAttachments[0].texture     = drawable.texture;
rp.colorAttachments[0].loadAction  = MTLLoadActionClear;
rp.colorAttachments[0].storeAction = MTLStoreActionStore;
rp.colorAttachments[0].clearColor  = MTLClearColorMake(26/255.0,31/255.0,38/255.0,1.0);

// コマンドを積んで送る
id<MTLCommandBuffer> cb = [M.queue commandBuffer];
id<MTLRenderCommandEncoder> enc = [cb renderCommandEncoderWithDescriptor:rp];
[enc setRenderPipelineState:renderer.pso];

float t = SDL_GetTicks64() * 0.001f;                  // 経過秒
[enc setFragmentBytes:&t length:sizeof(float) atIndex:0]; // 小さな定数の更新
[enc setVertexBuffer:vbuf offset:0 atIndex:0];

[enc drawPrimitives:MTLPrimitiveTypeTriangle vertexStart:0 vertexCount:6];
[enc endEncoding];

[cb presentDrawable:drawable];   // 表示（スワップ）
[cb commit];                     // 実行を GPU へ提出
```

このフラグメント側の `setFragmentBytes` は**小サイズの即値**を素早く渡すのに向いた API で、フレームごとの時間 `t` を揺らぎの位相として渡すのに適しています。より大きなデータや多数のパラメータを渡すときは、`MTLBuffer` で管理し、`setFragmentBuffer` 等で束ねるのが一般的です（前述の 4KB 制限のため）。描画先の選択とクリア、パイプライン／頂点の束ね、描画コマンドの発行、そして `presentDrawable` による提示と `commit` による実行という**一連の段取り**が、Metal 流の「**毎フレームの描画**」の骨格です。([Apple Developer][7])

---

## 8. ここまでの全体像と、CPU 側で NDC を作っている理由

本教材では理解を優先し、**頂点座標の変換（ローカル → ワールド → ビュー → クリップ）を行わず**、CPU 側で**直接 NDC** を作って `[[position]]` に入れています。一般的な 3D では頂点シェーダ内で**行列を掛けて**クリップ空間へ運びますが、2D の矩形を画面へ置くだけなら **CPU で画面座標 →NDC** を行っても差し支えありません。パイプラインにとって重要なのは「**クリップ空間の位置を `[[position]]` で受け取り、ラスタライズへ渡す**」という規約が満たされていることです。Metal の変換規約やクリップ／NDC の概念は Apple の 3D 基礎資料が整理しており、ここでの最小例はそのうち「**`[[position]]` はクリップ空間**」を満たしています。([Apple Developer][6])

---

## 9. ビルドと配置

`.metal` から `.metallib` を作り、実行ファイルと同じディレクトリまたは `build/` に配置します。実行時は `NSBundle` あるいは相対パスで URL を組み立てて `newLibraryWithURL:` に渡します。SDL／Metal の組み合わせで**Retina 高 DPI** を扱う場合は、**毎フレーム `SDL_Metal_GetDrawableSize` → `layer.drawableSize`** の更新を忘れないでください。SDL の公式は「論理サイズと描画サイズを比較してスケールを得る」のが安全と明示しています。([wiki.libsdl.org][8])

```bash
# 例: シェーダのビルド（.metallib）
xcrun -sdk macosx metal -c shaders/Basic.metal -o build/Basic.air
xcrun -sdk macosx metallib build/Basic.air -o build/default.metallib

# 例: 本体のビルド（Objective-C++ + SDL + Metal）
clang++ -std=c++20 -O2 -fobjc-arc -arch x86_64 \
  core/main.mm -o tiny_sdl $(pkg-config --cflags --libs sdl2) \
  -framework Metal -framework QuartzCore -framework Cocoa -framework Foundation
```

---

## 10. まとめ：CPU ロジックは SDL、描画は Metal

メインループの**イベント処理**・**時間差分 `dt`**・**入力による速度と座標更新**は Day 1 と全く同じ構造で、**描画パートだけ**が「SDL の 2D 描画 API → Metal のパイプライン／ドロー」に置き換わりました。**描画先（CAMetalLayer の drawable）を毎フレーム受け取る**ところから**レンダパス**を作り、**コマンドバッファ**で包んで**コミット**する、という Metal の手順に沿うことで、以後は**シェーダを差し替えるだけで**照明・テクスチャ・ポストエフェクト等に拡張できます。`MTLRenderPassDescriptor` の `loadAction` / `storeAction` / `clearColor`、`presentDrawable` のタイミング、パイプラインのピクセルフォーマット整合など、基礎を正しく踏むことが最短の安定動作につながります。([Apple Developer][2])

---

## 11. 参考リンク（抜粋）

- SDL Metal 連携（ヘッダの説明とハンドルの意味） – SDL `SDL_metal.h`（CAMetalLayer バックの View ハンドルを返す） ([GitLab][1])
- 高 DPI と描画サイズの扱い（SDL の推奨：WindowSize と DrawableSize の比較） ([wiki.libsdl.org][8])
- Metal: コマンドキューを作る（`makeCommandQueue` / `newCommandQueue`） ([Apple Developer][4])
- Metal: レンダパス記述子（`MTLRenderPassDescriptor` と色アタッチメント） ([Apple Developer][2])
- Metal: コマンドバッファの提示とコミット（`presentDrawable` と表示の関係） ([Apple Developer][9])
- Metal: 頂点属性ディスクリプタ（`MTLVertexAttributeDescriptor`）と頂点バッファレイアウト（`MTLVertexBufferLayoutDescriptor`） ([Apple Developer][5])
- Metal: ライブラリから関数を取り出す（`MTLLibrary` の `makeFunction(name:)`）とバイナリアーカイブ（プリコンパイル） ([Apple Developer][2])
- Metal: set\*Bytes 系 API のサイズ上限（約 4KB、Feature Set Tables） ([Apple Developer][7])

---

### 補足（読み進めるときの目印）

本教材のコードは「**SDL で時間と入力 → CPU で NDC 頂点を用意 → Metal で塗る**」という最短ルートに固定しています。一般的な 3D 表現に向かうときは、頂点シェーダで**ローカル → ワールド → ビュー → クリップ**の行列積を行い、**テクスチャ座標**や**法線**などの属性も `[[attribute(n)]]` で受けて**補間**し、フラグメント段で素材（テクスチャ）やライティング式を組み合わせて最終色を出します。今日作った**パイプライン／頂点レイアウト／レンダパス／ドロー**という 4 点はそのまま土台になり、後は**シェーダの中身**と**頂点データ構造**を足していくだけです。

[1]: https://gitlab.liu.se/vinpo343/mahou/-/blob/main/include/SDL2/SDL_metal.h?utm_source=chatgpt.com "include/SDL2/SDL_metal.h · main · Vincent Pongolini / Mahou"
[2]: https://developer.apple.com/documentation/metal/mtlrendercommandencoder/setfragmentbytes%28_%3Alength%3Aindex%3A%29?language=objc&utm_source=chatgpt.com "setFragmentBytes:length:atIndex:"
[3]: https://developer.apple.com/documentation/quartzcore/cametallayer/nextdrawable%28%29?utm_source=chatgpt.com "nextDrawable() | Apple Developer Documentation"
[4]: https://developer.apple.com/documentation/Metal/MTLResource/storageMode?utm_source=chatgpt.com "storageMode | Apple Developer Documentation"
[5]: https://developer.apple.com/documentation/metal/mtlsamplerdescriptor/normalizedcoordinates?utm_source=chatgpt.com "normalizedCoordinates | Apple Developer Documentation"
[6]: https://developer.apple.com/documentation/metal/mtlcommandbuffer?utm_source=chatgpt.com "MTLCommandBuffer | Apple Developer Documentation"
[7]: https://developer.apple.com/documentation/metal/mtldevice/makelibrary%28filepath%3A%29?language=objc&utm_source=chatgpt.com "newLibraryWithFile:error: | Apple Developer Documentation"
[8]: https://wiki.libsdl.org/SDL2/SDL_GetDisplayDPI/raw?utm_source=chatgpt.com "https://wiki.libsdl.org/SDL2/SDL_GetDisplayDPI/raw"
[9]: https://developer.apple.com/documentation/metal/mtlrendercommandencoder/setvertexbufferoffset%28_%3Aindex%3A%29?language=objc&utm_source=chatgpt.com "setVertexBufferOffset:atIndex"
