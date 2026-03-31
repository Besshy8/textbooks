# Day5: 簡易CSSの適用（CSS文字列 → CSSOM → DisplayList）

Day4 では DOM ツリーを深さ優先探索でたどり、`<p>` を段落として扱って「描画命令の列（DisplayList）」に落とし込むことで、CSSなしでも DOM の内容を画面に出せるようにしました。Day5 ではこれに「ごく小さなCSS」を足して、`body{...} p{...}` のようなルールを読み取り、`<p>` の文字色やフォントサイズを変えた DisplayList を作れるようにします。CSS は本来とても複雑ですが、この章では「セレクタ（`body` / `p`）と宣言ブロック（`color` / `font-size`）の基本形だけ」を実装対象にします。CSS が「セレクタ」と「宣言（property:value）」からできている、という大枠は MDN の説明どおりです。([MDN ウェブドキュメント][1])

今回渡す CSS 文字列は空白を含めない設計にしており、次の文字列を入力とします。

```cpp
auto css = "body{font-size:18px;}p{color:#0072e4;font-size:36px;}";
```

---

Day4 では DisplayList の 1 命令は `{x, y, text}` だけでしたが、Day5 では「スタイル（色・フォントサイズ）」を反映するために、命令自体が `SDL_Color` と `TTF_Font*` を持つようにします。さらに、DOM を DisplayList に変換する `build_display_list` が CSSOM（ルール列）を受け取り、`p` を描画するときに CSSOM を参照して色とサイズを決めるようにします。

```cpp
struct DrawTextCmd { 
    int x,y; 
    std::string text;  
    SDL_Color c; 
    TTF_Font* font;
};
```

## 3. css.h / css.cpp の追加（CSSOMを作る最小実装）

### 3.1 CSSOM(Style と Rule の追加)

Day5 では CSSOM を「ルールの配列」として表現し、各ルールは「セレクタ文字列」と「そのセレクタに書かれていたスタイル」を持つようにしています。

```cpp
struct Style{ 
    bool hasC = false;
    bool hasS = false;
    SDL_Color c{0,0,0,255};
    int px = 18;
};

struct Rule{ 
    std::string sel;
    Style st;
};
```

`hasC/hasS` は「そのプロパティが CSS に書かれていたか」を表すフラグで、カスケード（後述）で “書かれているものだけ上書きする” ために使います。([MDN ウェブドキュメント][1])

```cpp
static int hex2(char a,char b){
  auto v=[](char x){
    x=std::tolower((unsigned char)x);
    return (x<='9') ? x-'0' : 10+x-'a';
  };
  return v(a)*16+v(b);
}
```

この関数は、CSS の `#RRGGBB` 表記のうち `RR` や `GG` のような **16進2桁**を、0〜255 の **整数値（1バイトの色成分）**に変換するための関数です。無名関数 `v` は 16進の **1文字**（`'0'..'9'` または `'a'..'f'` / `'A'..'F'`）を 0〜15 に直します。`std::tolower((unsigned char)x)` で大文字を小文字に揃えているのは、`A..F` と `a..f` を同じ処理で扱うためです。`tolower` は引数が `unsigned char` で表せない値だと未定義動作になり得るため、`(unsigned char)` にキャストして渡しています。([en.cppreference.com][1]) 最後の `return v(a)*16+v(b);` は、上位桁（`a`）を 16 倍して下位桁（`b`）を足し、2桁の16進を 10進の 0〜255 に合成しています。


```cpp
std::vector<Rule> parse_css(std::string css){

  std::vector<Rule> rs; 
  size_t i = 0;

  while((i = css.find('{',i)) != std::string::npos){
    size_t s0 = css.rfind('}',i); 
    s0 = (s0==std::string::npos) ? 0 : s0+1;
    std::string sel = css.substr(s0, i-s0); 

    size_t j = css.find('}', i); 
    std::string body = css.substr(i+1, j-i-1); 
    Rule r{sel, {}};
    for(size_t p=0;;) { 
      size_t q = body.find(';',p); 
      std::string d = body.substr(p, q-p); 

      if(d.find(':') != std::string::npos){
        auto k = d.find(':'); 
        auto key = d.substr(0,k), val = d.substr(k+1);

        if(key=="font-size"){ 
          r.st.hasS=true; 
          r.st.px=std::stoi(val); 
        }
        if(key=="color"){ 
          r.st.hasC = true; 
          r.st.c = { (Uint8)hex2(val[1],val[2]), (Uint8)hex2(val[3],val[4]), 
                      (Uint8)hex2(val[5],val[6]), 255 }; 
        }
      } 
      if(q==std::string::npos) {break;} 
      p = q+1;
    }
    rs.push_back(r); 
    i = j+1;
  } 
  return rs;
}
```

`parse_css` は、CSS 文字列を **Rule（セレクタ＋Style）**の配列に分解して返します。今回の実装 では CSS を `body{...}p{...}` のような **空白なしの直列の文字列**で受け取る前提なので、トリムやコメント処理はせず、「`{` と `}` と `;` と `:` だけで切る」設計にしています。([MDN ウェブドキュメント][2])

まず `while((i = css.find('{',i)) != std::string::npos)` で、`{` を見つけるたびに 1 ルールずつ処理します。`find` は「指定位置以降で最初に現れる場所」を返し、見つからなければ `npos` を返します。([en.cppreference.com][3]) 次に `s0 = css.rfind('}',i)` で「直前のルールの `}`」を右から左へ探し、見つからない場合は `s0=0`（先頭）にします。`rfind` は右から左へ検索し、見つからなければ `npos` を返します。([en.cppreference.com][4]) その `s0` から `{` の直前までを `substr` で切り出したものを `sel` に代入します。(ここには `"body"` や `"p"` が入ります。`substr(pos,count)` が部分文字列を返します）)。([en.cppreference.com][3])

次に `j = css.find('}', i)` で対応する `}` を探し、`body = css.substr(i+1, j-i-1)` で `{` と `}` の中身（宣言列）を取り出します。例えば `p{color:#0072e4;font-size:36px;}` なら `body` は `color:#0072e4;font-size:36px;` です。`for(size_t p=0;;)` は無限ループで 、`q = body.find(';',p)` で `;`の位置を探し、`d = body.substr(p, q-p)` で切り出します。宣言が `key:val` 形式なら `:` の位置 `k` を探して `key` と `val` に分けます。

`key=="font-size"` の場合は `r.st.hasS=true; r.st.px=std::stoi(val);` で数値を読み取ります。`std::stoi` は（先頭の空白を飛ばした後）**数字として読めるところまで**を数値として変換し、`"36px"` のように後ろに文字が続く場合でも先頭の数値部分を読んで止まる挙動をします。([en.cppreference.com][5]) `key=="color"` の場合は `#RRGGBB` 前提で `val[1]..val[6]` を `hex2` で3成分に変換して `SDL_Color` に詰めています。

最後に `if(q==std::string::npos) {break;}` で `;` がもう見つからない（＝宣言列の最後まで来た）ときに宣言ループを抜け、完成した `Rule r` を `rs.push_back(r)` で配列に追加します。`i = j+1` で次のルール探索を `}` の次から再開し、CSS全体を最後まで処理したら `rs` を返します。

---

```cpp
Style style_for(const std::vector<Rule>& rs, const std::string& tag){
  Style s;
  for (const auto& r : rs) {
    if (r.sel == "body") {
      if (r.st.hasC) s.c  = r.st.c;
      if (r.st.hasS) s.px = r.st.px;
    }
  }
  for (const auto& r : rs) {
    if (r.sel == tag) {
      if (r.st.hasC) s.c  = r.st.c;
      if (r.st.hasS) s.px = r.st.px;
    }
  }
  return s;
}
```

`style_for` は、CSSOM（`Rule` の配列）から「このタグ（例: `"p"`）に適用する **最終スタイル**」を計算する関数です。今回の実装では最小実装としてカスケードを「まず `body` の宣言をデフォルトとして反映し、その後に対象タグの宣言があればプロパティ単位で上書きする」というルールにしています。([MDN ウェブドキュメント][2])

具体的には、最初の `for` で `r.sel=="body"` のルールを探し、`hasC/hasS` が立っているプロパティだけを `s` にコピーします。次の `for` で `r.sel==tag`（たとえば `"p"`）のルールを探し、同様に `hasC/hasS` が立っているものだけを `s` にコピーします。この 2 段階にすることで、たとえば `body{font-size:18px;}` と `p{color:#0072e4;font-size:36px;}` があったとき、`p` の `font-size` が **body の 18px を 36px に置き換える**（そして `color` は `p` で初めて決まる）という結果になります。(仮に`body{font-size:18px;}` と `p{color:#0072e4;}`の場合は、colorはpのものが適用されますが、fontはbodyのものが適用されます。)

[1]: https://en.cppreference.com/w/cpp/string/byte/tolower.html?utm_source=chatgpt.com "std::tolower"
[2]: https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Syntax/Introduction?utm_source=chatgpt.com "Introduction to CSS syntax: declarations, rulesets, and ..."
[3]: https://en.cppreference.com/w/cpp/string/basic_string/find.html?utm_source=chatgpt.com "std::basic_string<CharT,Traits,Allocator>::find"
[4]: https://en.cppreference.com/w/cpp/string/basic_string/rfind.html?utm_source=chatgpt.com "std::basic_string<CharT,Traits,Allocator>::rfind"
[5]: https://en.cppreference.com/w/cpp/string/basic_string/stol?utm_source=chatgpt.com "std::stoi, std::stol, std::stoll"

---

Day4 の R キー処理は DOM を作って DisplayList を作るだけでしたが、Day5 ではその間に `parse_css(css)` を挟んで CSSOM を作り、`build_display_list(dom, font, cssom)` に渡しています。

```cpp
auto css = "body{font-size:18px;}p{color:#0072e4;font-size:36px;}";
std::vector<Rule> cssom = parse_css(css);
dl = build_display_list(dom, font, cssom);
```

```cpp
static void draw_display_list(SDL_Renderer* ren, const DisplayList& dl){
    //SDL_Color col{0,0,0,255}; // RGB black
    for(const auto& cmd : dl){
        SDL_Surface* s = TTF_RenderText_Blended(cmd.font, cmd.text.c_str(), cmd.c); // image on CPU mem
        ...
```

描画側は `cmd.c` `cmd.font`を使ってcssの情報をレンダリングに適用します。テキストを surface にレンダリングする `TTF_RenderText_Blended` は「指定色で 32-bit ARGB surface を新規確保して返す」関数です。

---

## まとめ

今回は前回DisplayListの作成と描画に、用意した簡易的なCSSを適用しました。この実装も非常に小さいもので、改善と拡張の余地が大量にあるのでこれを元に機能を追加してみてください。次回は最終回で、簡単なJSを実装できるようにします。



[1]: https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Syntax/Introduction?utm_source=chatgpt.com "Introduction to CSS syntax: declarations, rulesets, and ..."
[2]: https://wiki.libsdl.org/SDL2_ttf/TTF_RenderText_Blended?utm_source=chatgpt.com "SDL2_ttf/TTF_RenderText_Blended - SDL2 Wiki"
[3]: https://wiki.libsdl.org/SDL2_ttf/TTF_SetFontSize?utm_source=chatgpt.com "SDL2_ttf/TTF_SetFontSize - SDL2 Wiki"
[4]: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color?utm_source=chatgpt.com "color - CSS | MDN - Mozilla"
[5]: https://wiki.libsdl.org/SDL3/SDL_CreateTextureFromSurface?utm_source=chatgpt.com "SDL3/SDL_CreateTextureFromSurface"
