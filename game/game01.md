# Day 1 最初ランタイムの作成

早速まず、自作ゲームエンジンの最小コアを作っていきましょう。(main.cpp を作成してください。)
以降は、今回作成するゲームエンジンのソースコードを解説をしていきます。(上から実装をしていけば
ソースコード全体が完成しますが、完全版は GitHub にアップロードしています。)

```cpp
#include <SDL.h>
#include <cstdio>
#include <algorithm>

int main() {
  if (SDL_InitSubSystem(SDL_INIT_VIDEO | SDL_INIT_EVENTS | SDL_INIT_TIMER) != 0) {
    std::fprintf(stderr, "SDL_Init: %s\n", SDL_GetError());
    return 1;
  }
```

`SDL_InitSubSystem` は（`SDL_INIT_VIDEO`）、入力イベント（`SDL_INIT_EVENTS`）、タイマ（`SDL_INIT_TIMER`）の各サブシステムを初期化します。これにより SDL が OS ごとのネイティブ API を内部でまとめて扱えるようになります。初期化に失敗した場合はエラーメッセージを表示して終了します。SDL の初期化フラグやサブシステムの意味については公式ドキュメントを参照してください。([wiki.libsdl.org][1])

```cpp
  const int W = 800, H = 600;

  SDL_Window* window = SDL_CreateWindow(
      "BeEngine",
      SDL_WINDOWPOS_CENTERED,
      SDL_WINDOWPOS_CENTERED,
      W,
      H,
      SDL_WINDOW_RESIZABLE
    );

  if (!window) {
    std::fprintf(stderr, "SDL_CreateWindow: %s\n", SDL_GetError());
    return 1;
  }
```

次に、幅 800、高さ 600 のリサイズ可能なウィンドウを中央に作成します。(ここでやっていることは、Unity や Unreal を立ち上げたときに自動で作られる「ゲーム表示用ウィンドウ」を、自分の手で 1 行ずつ用意しているイメージです。) ウィンドウ生成に失敗したら即終了します。

```cpp
  SDL_Renderer* renderer = SDL_CreateRenderer(
      window,
      -1,
      SDL_RENDERER_ACCELERATED | SDL_RENDERER_PRESENTVSYNC
    );

  if (!renderer) {
    std::fprintf(stderr, "SDL_CreateRenderer: %s\n", SDL_GetError());
    return 1;
  }
```

続いてこのウィンドウに紐づく `SDL_Renderer` を作成します。`SDL_RENDERER_ACCELERATED` は可能なら GPU を使う指定、`SDL_RENDERER_PRESENTVSYNC` は `SDL_RenderPresent` をモニタのリフレッシュに同期させ、フレームレートがディスプレイ側にロックされる指定です（一般的にはティアリング防止とスムーズな描画のために使われます。これについてはのちに while 文が出てきた時に説明します）。ここまでで「ウィンドウ + 2D 描画コンテキスト」が揃います。([wiki.libsdl.org][2])

```cpp
  float px = W*0.5f, py = H*0.5f;
  const int PW = 80, PH = 80;
  const float SPEED = 400.0f; // px/sec

  bool running = true;
  Uint64 last_ms = SDL_GetTicks64();
```

このゲームでは「画面の真ん中にある 80x80 の赤い四角」をプレイヤーとして扱います。プレイヤーの中心座標 `px, py` とサイズ `PW, PH` を定義し、1 秒あたり 400 ピクセル動く速度 `SPEED` を用意しています。同時に、ゲームループを継続するかどうかのフラグ `running` と、前のフレーム時刻 `last_ms` を格納する変数を用意します。(`last_ms`はこのあとのゲームのメインロジック(while 文)で 1 ループにかかる経過時間 `dt` を求めることで更新していきます。)

```cpp
  while (running) {
    SDL_Event e;
    while (SDL_PollEvent(&e)) {
      if (e.type == SDL_QUIT) running = false;
      if (e.type == SDL_KEYDOWN && e.key.keysym.sym == SDLK_ESCAPE) running = false;
    }
```

ここからがメインループ、つまり「1 周で 1 フレーム分の処理を行うループ」です。今回のゲームエンジンは while 文 1 周で 1 フレームを画像をレンダリングします(while 文 1 ループで 1 枚の画像が出力されます)。最初の `while (SDL_PollEvent(&e))` は SDL のイベントキューから未処理のイベントをすべて取り出して処理する役割を持ちます。OS は、キーボード入力といった外部からの物理的な状態を内部に記録しており、`SDL_PollEvent` は OS から届いた入力やウィンドウ操作を while 文の先頭で SDL 内部に取り込んだうえで 一件ずつ返していく関数です。ウィンドウの × ボタンが押された場合は `SDL_QUIT` フラグが ON になり `running = false` にし、Esc キーが押されても同様に終了します。([Stack Overflow][3])

(とりあえず確認はここまでした。)

```cpp
    Uint64 now_ms = SDL_GetTicks64();
    float dt = (now_ms - last_ms) / 1000.0f;
    last_ms = now_ms;
```

次に `SDL_GetTicks64` を使って現在時刻（SDL 開始からの経過ミリ秒）を取得し、前回フレームからの差分を秒に直して `dt` として使います。この `dt` は「この 1 フレームが現実時間でどれくらい長かったか」を表し、のちの移動計算で `SPEED * dt` とすることで「フレームレートに関わらず 1 秒あたりの移動距離を一定にする」というゲームの定番テクニックを実現しています。

```cpp
    const Uint8* k = SDL_GetKeyboardState(nullptr);
    float vx = 0.f, vy = 0.f;
    if (k[SDL_SCANCODE_LEFT])  vx -= SPEED;
    if (k[SDL_SCANCODE_RIGHT]) vx += SPEED;
    if (k[SDL_SCANCODE_UP])    vy -= SPEED;
    if (k[SDL_SCANCODE_DOWN])  vy += SPEED;
```

ここでは `SDL_GetKeyboardState(nullptr)` によって SDL が内部に保持している「すべてのキーの現在押下状態配列」へのポインタを取得し、その配列を `SDL_SCANCODE_LEFT` などのスキャンコードで参照して矢印キーが押されているかどうかを判定しています。押されているキーに応じて `vx, vy` に `SPEED` を足し引きすることで、そのフレームにおける移動方向と大きさ（速度ベクトル）を決めています。この配列は「イベント処理が終わったあとの現在状態」を表し、押しっぱなしの入力を扱うのに向いています（押してすぐ離すような一瞬の入力を厳密に拾いたい場合は `SDL_KEYDOWN/UP` イベントと `timestamp` を使う必要がありますが、このサンプルではシンプルさを優先してスナップショットのみを利用しています）。([wiki.libsdl.org][4])

```cpp
    px += vx * dt;
    py += vy * dt;
```

そして決めた速度ベクトルに経過時間 `dt` を掛けることで、新しい位置 `px, py` を計算します。これは「距離 = 速度 × 時間」というそのままの式で、`dt` を挟むことで 30 FPS でも 144 FPS でも 1 秒あたりの移動距離が同じになります。これが「ゲームループの中で時間を意識してロジックを更新する」という、エンジン内部のごく基本的な形です。

```cpp
    px = std::clamp(px, (float)PW*0.5f, (float)W - PW*0.5f);
    py = std::clamp(py, (float)PH*0.5f, (float)H - PH*0.5f);
```

続いて `std::clamp` によって位置を画面内に収めています。ここではプレイヤー矩形の中心が左端から `PW/2` 以上、右端から `PW/2` 以内（上下も同様）になるよう制限し、それを超えた場合は境界値に「丸める」だけの処理を行っています。これは物理的に「壁に当たったら跳ね返る」という衝突応答ではなく、「画面外にはみ出さない」という単純な制約ロジックです。

```cpp
    SDL_SetRenderDrawColor(renderer, 26,31,38,255);
    SDL_RenderClear(renderer);
```

描画パートでは、まず `SDL_SetRenderDrawColor` で現在の描画色を暗い灰色（背景色）に設定し、`SDL_RenderClear` でバックバッファ全体をその色で塗りつぶします。これにより前フレームの描画内容はリセットされ、このフレームに必要なものだけを改めて描く「毎フレーム全描画」という分かりやすいパターンになっています。

```cpp
    SDL_Rect r{ (int)(px - PW/2), (int)(py - PH/2), PW, PH };
    SDL_SetRenderDrawColor(renderer, 235,90,70,255);
    SDL_RenderFillRect(renderer, &r);
```

次に、プレイヤーの中心座標 `px, py` から矩形の左上座標を計算して `SDL_Rect` を作成し、描画色を赤系に切り替えて `SDL_RenderFillRect` でその矩形を塗りつぶします。SDL の 2D 描画は「現在の描画色を設定してからプリミティブ描画関数を呼ぶ」というスタイルなので、背景とプレイヤーで色を切り替えているわけです。この座標系は左上が (0,0)、右に行くと x 正、下に行くと y 正という、典型的なスクリーン座標になっています。

```cpp
    SDL_RenderPresent(renderer);
  }
```

最後に `SDL_RenderPresent` を呼ぶことで、ここまでバックバッファに描いてきた内容を画面に提示します。VSync を有効にしているため、この提示はディスプレイのリフレッシュタイミングに同期して行われ、結果として「メインループ 1 周につき 1 枚の完成画像（1 フレーム）」が安定して表示されます。`SDL_RenderPresent` を呼んだあとのバックバッファ内容は保証されないため、次のフレームでも毎回 `SDL_RenderClear` から描き直すのが正しい使い方です。([Simple Directmedia Layer][5])

```cpp
  SDL_DestroyRenderer(renderer);
  SDL_DestroyWindow(window);
  SDL_Quit();
  return 0;
}
```

ループを抜けたら、作成したレンダラーとウィンドウを破棄し、`SDL_Quit` で SDL のサブシステムを終了させて、確保していたリソースをきちんと解放してプログラムを終了します。ここまでが、最小限の「自作ゲームエンジンランタイム」の 1 フレームの流れです。SDL が OS 寄りの面倒を受け持ち、自分のコードがゲームループ・入力処理・時間管理・ロジック更新・描画の役割を担っている構造になっていることが分かるはずです。この骨組みは、そのまま ECS やデータ指向設計、ジョブシステム、マルチスレッド化、独自レンダラー、AI 統合などに発展させるための基礎になります。その際の背景知識として、たとえば Cygames によるデータ指向設計の記事（`https://tech.cygames.co.jp/archives/2843/`）、Unity の Job System 解説（`https://docs.unity3d.com/6000.2/Documentation/Manual/job-system-overview.html`）、Unreal Engine のタスクシステム解説（`https://dev.epicgames.com/documentation/en-us/unreal-engine/tasks-systems-in-unreal-engine`）、および Work Stealing の概要（`https://en.wikipedia.org/wiki/Work_stealing`）などを合わせて読むと、この小さなループが将来どのようにスケールしていくのかイメージしやすくなります。 ([DEV Community][6])

[1]: https://wiki.libsdl.org/SDL2/SDL_Init?utm_source=chatgpt.com "SDL2/SDL_Init"
[2]: https://wiki.libsdl.org/SDL3/SDL_CreateRenderer?utm_source=chatgpt.com "SDL3/SDL_CreateRenderer"
[3]: https://stackoverflow.com/questions/30738868/sdl2-main-game-loop?utm_source=chatgpt.com "SDL2 main game loop - c++"
[4]: https://wiki.libsdl.org/SDL2/SDL_GetKeyboardState?utm_source=chatgpt.com "SDL2/SDL_GetKeyboardState"
[5]: https://discourse.libsdl.org/t/calling-sdl-renderpresent/20384?utm_source=chatgpt.com "Calling SDL_RenderPresent - SDL Development"
[6]: https://dev.to/patrickodacre/understanding-frame-rates-and-smooth-entity-movement-devlog-2f3p?utm_source=chatgpt.com "Understanding Frame Rates and Smooth Entity Movement"
