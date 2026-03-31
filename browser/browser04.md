# Day4: DOMツリーを画面に描画する

Day3 までで、HTML をトークナイズして開始タグ(StartTag)・終了タグ(EndTag)・テキスト(Text)の列に分解し、その列から DOM ツリー（`DomTree`）を構築できるようになりました。Day4 では、その DOM ツリーを **描画命令の列（DisplayList）** に変換し、SDL2 で描画します。全てのhtmlタグを実装するのは途方もないので、今回はDOMの内容を「段落（`<p>`）ごとに別の行に表示できる」ところのみを実装します。

この章では CSS を扱いません。(CSSは次章で扱います。) なので今回、HTML のタグは「見た目のスタイルを決める」というよりも、「どこで改行するか・どこを段落として扱うか」といった **位置計算のための情報**として使います。具体的には、今回の実装では `<p>` だけが段落として意味を持ち、`<div>` や `<body>` は「子を持つノード」として DOM ツリーをたどるためだけに利用します。

具体的には day3で実装したDOMツリー を `build_display_list(dom, font, w)` に渡して DisplayList に変換し、その DisplayList を `draw_display_list(ren, font, dl)` で描画します。(後述)

DisplayList は、「この座標`x,y`にこの文字列`text`を描け」という命令の配列です。DOM の木構造のまま描こうとすると、段落やテキストのまとまり、描画位置が決まらないため、 “描画のための一次元の命令列” に変換して、SDLに渡すことで描画(レンダリング)をします。これは将来 CSS を入れるときにも、レイアウト（座標決定）と描画（ペイント）を分離できるため、拡張しやすい構造になります。

---

## DisplayListの作成と描画

まずは`layout.h` を作成し、次の構造体を定義します。

```cpp
#ifndef LAYOUT_H
#define LAYOUT_H

#include <SDL_ttf.h>
#include <string>
#include <vector>
#include "tokenizer.h"

struct DrawTextCmd { 
    int x,y; 
    std::string text;  
};
using DisplayList = std::vector<DrawTextCmd>;

// create display list (for drawing)
DisplayList build_display_list(const DomTree* root, TTF_Font* font);

#endif // LAYOUT_H
```

`DrawTextCmd` は「描画命令 1 個」を表していて、`x,y` が描画位置、`text` が描く文字列です。`DisplayList` はそれを並べた配列で、描画側はこの配列を先頭から順に処理するだけで画面に文字を出せます。(基本的にはGPUは指定されたメモリにロードされた(流れてきた)描画命令をそのまま描画するだけです。これは自作ゲームエンジンでGPUレンダリング(OpenGL, Vulkan, Metalなど)の場合でも同じです。)

次に`layout.cpp` を作成し、 `collect_text` 関数を作成します。この関数はDOM ツリーの部分木から `Text` ノードの内容を集めて、1 本の文字列にまとめる関数です。

```cpp
static void collect_text(const DomTree* n, std::string& out){
    auto &e = n->element;
    if(e.type==Token::Type::Text){ 
        out += e.data;
        };
    for(auto &ch: n->children) {
        collect_text(ch.get(), out);
    };
}
```

ここでは「深さ優先探索(DFS)で木をたどり、Text に出会ったら `out` に足す」という処理を行っています。DFSは、木の構造を走査するときの方法の一つで、「子のノードまで最後まで下がって、一番最下層に着いたら親に戻る」ような方法です。(このほかに幅優先探索というものもあります。)　`for(auto &ch: n->children)` は `children`（`std::vector<std::unique_ptr<DomTree>>`）を格納順に 1 個ずつ取り出して走査し、`ch.get()` でその子ノードの生ポインタを得て再帰呼び出しします。再帰が終わると呼び出し元へ戻り、次の子へ進むことで、結果として DOM 全体が深さ優先に探索されます。


次に`layout.cpp`に以下の `build_display_list` 関数を追加します。

```cpp
DisplayList build_display_list(const DomTree* root, TTF_Font* font, int vw){
    DisplayList dl;
    int x0 = 16, y = 16;
    int lineH = TTF_FontHeight(font) + 4;
    int pMargin = 8;

    std::function<void(const DomTree*)> walk = [&](const DomTree* n){
        if(!n) return;
        const auto& e = n->element;

        if(e.type == Token::Type::StartTag && e.name == "p"){
            std::string text; 
            collect_text(n, text);
            dl.push_back({x0, y, text}); 
            y += lineH + pMargin;                       
            return;
        }
        for(const auto& ch : n->children) {
            walk(ch.get());
        };
    };
    walk(root);
    return dl;
}
```

ここではまず描画開始位置として `x0=16, y=16` を決め、行送りの基準として `lineH` を作っています。`TTF_FontHeight(font)` は「ロードしたフォントの高さ（ピクセル）」を返します。([SDL][1]) これに `+4` を足して、行間を少し空けています。

次に `walk` という再帰関数を用意し、`walk(root)` から DOM を深さ優先で探索します。探索中に `<p>` の開始タグノードに出会ったら、その `<p>` の部分木のテキストを `collect_text` で 1 本に集めて `dl.push_back({x0, y, text})` として描画命令のリストに追加します。最後に `y += lineH + pMargin;` で描画位置を下へ進め、次の段落を別の行に描けるようにします。これによって HTML が `<p>...</p><p>...</p>` と並んでいれば、２回目の`<p>`タグがきた時に1回目より下の位置に描画されます。

一方で `<div>` や `<body>` といった`<p>` に当たらないノードは単に `children` を再帰でたどるだけなので、DisplayList の内容には直接入ってきません。(探索の「通り道」として存在しているだけです。) 

次に`main.cpp` に以下のような関数を定義します。

```cpp
static void draw_display_list(SDL_Renderer* ren, TTF_Font* font, const DisplayList& dl){
    SDL_Color col{0,0,0,255};
    for(const auto& cmd : dl){
        SDL_Surface* s = TTF_RenderText_Blended(font, cmd.text.c_str(), col); 
        if(!s) continue;
        SDL_Texture* t = SDL_CreateTextureFromSurface(ren, s);
        SDL_Rect dst{cmd.x, cmd.y, s->w, s->h};
        SDL_FreeSurface(s);
        if(t){
            SDL_RenderCopy(ren, t, nullptr, &dst);
            SDL_DestroyTexture(t);
        }
    }
}
```

`TTF_RenderText_Blended` は、文字列をレンダリングして **SDL_Surface（CPUメモリ上の画像）** を生成します。(SDL_ttf のチュートリアルでも「SDL_ttf はまず surface にレンダリングするので、renderer で描くには texture に変換する必要がある」と説明されています) ([willusher.io][2]) 生成された surface は `SDL_Surface*` として返り、失敗した場合は null なので `if(!s) continue;` でコード全体が落ちないようにしています。

次に `SDL_CreateTextureFromSurface(ren, s)` を呼ぶと、surface から **SDL_Texture（renderer/GPU が扱いやすい形式）** を作れます。この関数は「surface を変更もしないし、解放もしない」と明記されています。([SDL3][3]) よって、
数行下に `SDL_FreeSurface(s);` が必要になります。texture 側も使い終わったら `SDL_DestroyTexture(t);` で解放します。

`SDL_Rect dst{cmd.x, cmd.y, s->w, s->h};` の `s->w` と `s->h` は「作った surface の幅と高さ（ピクセル）」で、dst をそれに合わせることで **等倍で描画**できます。([Simple Directmedia Layer][4])

最後に `SDL_RenderCopy(ren, t, nullptr, &dst);` で texture 全体を `dst` の位置に貼り付け、画面に出します。

---

## main.cpp （RキーでDOM→DisplayListを更新し、毎フレーム描画する）

`main.cpp` では `DisplayList dl;` をグローバルに置き、R キーで HTML を処理したタイミングで `dl` を作り直す作業が必要になります。描画ループでは毎フレーム背景をクリアしてから `draw_display_list(ren, font, dl);` を呼びます。(SDL は基本的に「前フレームの内容が残る」保証がないため、毎フレーム描き直すのが素直です。)

(TODO commit hash(6a64de)からmain.cppの細かい部分の差分確認)

---

## まとめ

Day4 では、DOM ツリーという木構造を「描画命令の配列（DisplayList）」に変換してから描画する、という処理を実装しました。DOM の探索には深さ優先探索(DFS)を使い、`<p>` に出会ったときだけ段落としてテキストを集めて 1 行分の命令にし、段落ごとに `y` を計算して縦に並べました。描画では SDL_ttf を使ってテキストを surface として生成し、それを texture に変換して renderer して描画しました。([SDL3][3])

次の章(day5)では簡単なCSSレンダリング機能を実装します。

[1]: https://www.libsdl.org/projects/old/SDL_ttf/docs/SDL_ttf_29.html?utm_source=chatgpt.com "SDL_ttf 2.0.10: TTF_FontHeight"
[2]: https://www.willusher.io/sdl2%20tutorials/2013/12/18/lesson-6-true-type-fonts-with-sdl_ttf/?utm_source=chatgpt.com "Lesson 6: True Type Fonts with SDL_ttf"
[3]: https://wiki.libsdl.org/SDL2/SDL_CreateTextureFromSurface?utm_source=chatgpt.com "SDL2/SDL_CreateTextureFromSurface"
[4]: https://discourse.libsdl.org/t/sdl-rendercopy/19138?utm_source=chatgpt.com "SDL_RenderCopy - SDL Development"
