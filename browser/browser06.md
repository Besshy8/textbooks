# Day6: クリックで JavaScript を実行する（onclick → QuickJS → ブラウザ機能）

Day5 までで、DOM を DisplayList に落として SDL2 で描画し、さらに CSS 文字列をパースして「色」と「フォントサイズ」を DisplayList に反映できるようになりました。Day6 ではここに “最小の JavaScript 実行” を加えます。HTML の `<p onclick="...">` のような属性に書かれた文字列を、クリック時に JavaScript として評価し実行することです。JavaScript の構文解析や評価規則を自前で作ることができます(Rustのブラウザ本は実際にJSのエンジンも自作しています)が、今回は埋め込み用 JS エンジンとして QuickJS を使い、文字列を `JS_Eval` に渡して評価させます。一方、QuickJS 側に `alert` や `count` のような “ブラウザっぽい機能” を渡すために、C++ の関数や値を QuickJS のグローバルオブジェクトへ登録します。(`alert`はQuickJSの機能として提供されていないので、JSを解釈した時に、alertという文字列が来たら、こちら側で用意する(後述)C++のalert関数を実行するという処理を行います。)QuickJS は `JS_Eval()` でスクリプト文字列を評価できることが公式ドキュメントに明記されています。 ([bellard.org][1])


まず「JS の実行環境（QuickJS）を保持する `JS` 構造体」を追加し、次に「DisplayList の各命令にクリック可能領域（box）と onclick で呼び出すJSのコードを文字列として持たせ」、最後に「SDL のマウスクリックイベントを拾って、当たり判定が一致した命令の onclick を QuickJS に渡して実行する」という流れを追加しています。SDL のマウスクリックは `SDL_MOUSEBUTTONDOWN` 、座標は `event.button.x / y` に入ります。 ([wiki.libsdl.org][2])


```cpp
static JSValue js_alert(JSContext* ctx, JSValueConst, int argc, JSValueConst* argv){
    const char* s = JS_ToCString(ctx, argv[0]);
    SDL_ShowSimpleMessageBox(SDL_MESSAGEBOX_INFORMATION, "alert", s ? s : "", nullptr);
    if(s) JS_FreeCString(ctx, s);
    return JS_UNDEFINED;
}
```

この関数は「JavaScript から呼べる `alert()` 」を C++ で用意している部分です。onclick 文字列に `alert('hi')` が書いてあった場合、QuickJS はその `alert` 関数を呼ぼうとしますが、QuickJS 自体はブラウザではないので標準で `alert` を持っていません。そこで C++ 側で `js_alert` を作り、あとでグローバルへ `alert` という名前で登録します。C++側で準備するalert機能は今回、`SDL_ShowSimpleMessageBox` という “モーダルのメッセージボックス” を出し、ユーザが閉じるまで呼び出しスレッドをブロック関数を用います。 ([wiki.libsdl.org][3])

```cpp
void JS::init(){
    rt = JS_NewRuntime();
    ctx = JS_NewContext(rt);
    JSValue g = JS_GetGlobalObject(ctx);
    JS_SetPropertyStr(ctx, g, "alert", JS_NewCFunction(ctx, js_alert, "alert", 1));
    JS_SetPropertyStr(ctx, g, "count", JS_NewInt32(ctx, 0));
    JS_FreeValue(ctx, g);
}
```

`init()` は QuickJS の「実行環境（ランタイム＋コンテキスト）」を作り、グローバルオブジェクトに `alert` と `count` を作ります。QuickJS は `JS_NewRuntime` と `JS_NewContext` で評価環境を作り、`JS_GetGlobalObject` でグローバル環境を取得してプロパティを登録する流れです。 ([docs.sheetjs.com][4])
ここで `JS_NewCFunction(ctx, js_alert, "alert", 1)` によって「C++ の関数ポインタを JavaScript の関数オブジェクトに変換」し、それを `"alert"` という名前で登録します。なのでonclick 側で `alert('hi')` と書くと QuickJS はその関数を見つけて呼べるようになります。同様に `"count"` は整数値を `JS_NewInt32` で作って登録し、onclick から `count += 1` のように更新できます。状態がクリックごとに保持されるのは、同じ `JSContext* ctx` を保持し続けて `JS_Eval` を繰り返しているためで、
JS 構造体が作られるたびに新しいプログラム環境が立ち上がる感じです。(Pythonのjupyter notebook(カーネル)みたいなイメージ) ([docs.sheetjs.com][4])

```cpp
void JS::exec(const std::string& code){
    JSValue v = JS_Eval(ctx, code.c_str(), code.size(), "<onclick>", JS_EVAL_TYPE_GLOBAL); 
    JS_FreeValue(ctx, v);
}
```

`exec()` は onclick に入っていた文字列を、そのまま JavaScript として評価する関数です。ここで重要なのは、`code` を自前でパースせず、QuickJS の `JS_Eval()` に丸投げしている点です。`count = count + 1` や `if (...) ...` のような文法や評価規則は QuickJS 側が処理します。ここまでhtml, cssのパースでは空白を入れないという暗黙の了解でズルをしていますが、今回JSはQuickJSが文字列のパースもしてくれるので嬉しいですね。QuickJS のドキュメントでも “スクリプト評価に `JS_Eval()` を使う” と説明されています。 ([bellard.org][1])

```cpp
int JS::count(){
    JSValue g = JS_GetGlobalObject(ctx);
    JSValue v = JS_GetPropertyStr(ctx, g, "count");
    int32_t out = 0; 
    JS_ToInt32(ctx, &out, v);
    JS_FreeValue(ctx, v); 
    JS_FreeValue(ctx, g);
    return (int)out;
}
```

`count()` は JavaScript 側のグローバル変数 `count` を C++ に取り出して “現在値を表示に反映する” ための関数です。クリック後に `SDL_SetWindowTitle` で `count=...` を表示しているので、JavaScript の状態が本当に更新されているかが目に見えるようになっています。ここでは `JS_GetPropertyStr` でグローバルの `"count"` を取り、`JS_ToInt32` で C++ の `int32_t` に変換しています。QuickJS は多くの API が `JSContext` と `JSValue` を中心に動く設計で、値は参照カウント管理されるので最後に `JS_FreeValue` を呼んで解放します。 ([docs.sheetjs.com][4])

```cpp
JS::~JS(){ if(ctx) JS_FreeContext(ctx); if(rt) JS_FreeRuntime(rt); }
```

デストラクタで作ったコンテキストとランタイムを解放します。


```cpp
std::string extract_onclick(const std::string& tag){
    auto p = tag.find("onclick=\""); 
    if(p==std::string::npos) return "";
    p += 9; 
    auto q = tag.find('"', p); 
    if(q==std::string::npos) return "";
    return tag.substr(p, q-p);
}
```

この関数は「タグ文字列から `onclick="..."` の中身だけを抜き出す」最小実装です。ここまでの実装では、JSを追加すると、p開始タグトークンの `name` には `p onclick="alert('hi'); count += 1"` のように “タグ名＋属性以降” が丸ごと入ります。よって単純に `onclick="` を探し、次の `"` までを切り出して onclick 文字列として使っています。

layout.hの`DrawTextCmd`も以下のように修正します。

```cpp
struct DrawTextCmd { 
    int x,y; 
    std::string text;  
    SDL_Color c; 
    TTF_Font* font;
    SDL_Rect box;
    std::string onclick;
};
```

Day5 との差分は `SDL_Rect box` と `std::string onclick` が増えた点です。`box` は “画面上の領域” を表し、`onclick` は “その領域がクリックされたときに実行する JavaScript” を表します。



```cpp
void dispatch_click(JS& js, const DisplayList& dl, int mx, int my){
    for(const auto& cmd: dl){
        if(cmd.onclick.empty()) continue;
        const SDL_Rect& b = cmd.box;
        if(mx>=b.x && mx<b.x+b.w && my>=b.y && my<b.y+b.h){ 
            js.exec(cmd.onclick); 
            break; 
        }
    }
}
```

この関数は “画面上のクリック座標を、DisplayList のどの命令に当たったかに変換する” 部分です。Rクリックで作成されるDisplayListをすべて走査し、SDL のマウスボタンイベントから得た `mx,my` が、各 `DrawTextCmd` の `box`（描画したテキストの矩形）に含まれているかを判定し、ヒットした命令の `onclick` を `js.exec()` に渡して実行します。(よって今回のケースでは、Hello Worldを描画する`DrawTextCmd`がヒットし、`js.exec("alert('hi'); count += 1")`が実行されます。)SDL のクリックイベントが `SDL_MOUSEBUTTONDOWN` として通知され、どのボタンかは `event.button.button`、座標は `event.button.x/y` に入ります。 ([wiki.libsdl.org][2])


```cpp
if(e.type == Token::Type::StartTag && e.name[0] == 'p'){
    std::string text; 
    collect_text(n, text);
    Style st=style_for(css, "p"); 
    TTF_SetFontSize(font, st.px);
    int w=0,h=0;
    TTF_SizeText(font, text.c_str(), &w, &h);

    SDL_Rect box{ x0, y, w, h };
    std::string onclick = extract_onclick(e.name);

    dl.push_back({x0, y, text, st.c, font, box, onclick});
    y += (TTF_FontHeight(font)+4) + pMargin;                       
    return;
}
```

`box` は “クリック判定に使う矩形” で、テキストのピクセル幅と高さを `TTF_SizeText` で求めて作っています。`TTF_SizeText` は「その文字列をレンダリングしたときに必要な幅・高さをピクセルで返す」関数です。 ([wiki.libsdl.org][5])
先ほど `box` を構造体に追加したことで、SDL から来たクリック座標を “どのテキストをクリックしたか” に変換できます。`onclick` は `extract_onclick(e.name)` でタグ文字列から抜いた JavaScript の文字列です。

(なお細かいですが、`e.name[0] == 'p'` がシングルクォートになっています。 `e.name` が `p onclick="..."` のように属性を含むためで、Day5 のように `e.name == "p"` と一致比較するのはやめています。)



では`main.cpp`に手を加えます。

```cpp
JS js;
js.init();
```

`js.init()` でJS構造体の初期化をします。(イベントループに入る前に QuickJS の実行環境を作っておきます。) これを忘れると `ctx` が null のまま `JS_Eval` などを呼んで落ちます。(初めて自分がこのブラウザを実装した時に、この`js.init()`を忘れて、SIGSEGVでクリックした瞬間にブラウザが落ちました。)

```cpp
if(e.type == SDL_MOUSEBUTTONDOWN && e.button.button == SDL_BUTTON_LEFT){
    dispatch_click(js, dl, e.button.x, e.button.y);
    SDL_SetWindowTitle(win, ("count=" + std::to_string(js.count())).c_str());
}
```

ここが “クリックで JS を動かす” 本体です。SDL のイベントループは `SDL_PollEvent` でイベントを取り出し、`e.type` で分岐します。クリック時に `dispatch_click` を呼ぶことで、DisplayList の `box` に当たった命令の `onclick` が QuickJS に渡されて評価されます。評価中に `alert('hi')` が呼ばれると `js_alert` が呼ばれ、`SDL_ShowSimpleMessageBox` が表示されます。ブラウザのタイトルの部分でcountがクリックのたびにインクリメントされれば成功です。 ([wiki.libsdl.org][3])

---

## まとめ

最終回 では「HTML の onclick をクリックで動かす」という最小の “動的ページ” を実装しました。onclick の文字列は QuickJS の `JS_Eval` に渡して評価し、`alert` のようなブラウザ機能は C++ 側の関数を `JS_NewCFunction` で JavaScript 関数としてグローバルに登録することで実現しています。JS のグローバル変数 `count` は同じ `JSContext` を使い回すことでクリックごとに状態が保持され、C++ 側から `count()` で取り出してウィンドウタイトルに反映できました。入力と描画は DisplayList に `box` と `onclick` を持たせたところで、レンダリング時に計算したテキスト矩形をそのまま当たり判定に使うことで、「DOM を直接触らず」に “表示結果に対するクリック” を処理できるようになりました。

このブラウザはまだやっていないことがたくさんあります。(etcetc...)ここまでの実装はそれぞれのトピックが本当に最小実装になっている(ほとんどどの章も100行以内に収まっている)と思うので、ここからみなさん自分でこのブラウザを大きくしていってみてください。

[1]: https://bellard.org/quickjs/quickjs.html?utm_source=chatgpt.com "QuickJS Javascript Engine"
[2]: https://wiki.libsdl.org/SDL2/SDL_MouseButtonEvent?utm_source=chatgpt.com "SDL2/SDL_MouseButtonEvent"
[3]: https://wiki.libsdl.org/SDL2/SDL_ShowSimpleMessageBox?utm_source=chatgpt.com "SDL2/SDL_ShowSimpleMessageBox"
[4]: https://docs.sheetjs.com/docs/demos/engines/quickjs/?utm_source=chatgpt.com "Data Processing with QuickJS"
[5]: https://wiki.libsdl.org/SDL2_ttf/TTF_SizeText?utm_source=chatgpt.com "SDL2_ttf/TTF_SizeText - SDL2 Wiki"
