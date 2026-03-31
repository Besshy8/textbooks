# HTML トークナイザ：受け取った HTML を構文単位に分解する

第 2 章では、ブラウザが HTML の内容を理解するための最初のステップとして、自分で HTML をトークンに分解する処理について説明します。既に HTTP/1.1 クライアントを実装し、ページを取得してきたところですが、HTML は単なる文字列ではなく、タグとテキストが混在する構造です。この混在した文字列をそのまま解釈しようとしても意味を理解することはできないため、まずは構文の最小単位である「トークン」に分解する必要があります。この章では、そのプロセスであるトークナイズを自作します。本実装では属性やコメント、doctype といった HTML の細かい仕様にはまだ対応していませんが、基本的なタグとテキストを切り分ける処理としては十分なものになっています。

まず最初に、C++ の `struct` を用いてトークンを表すデータ型を定義しています。トークンは HTML をトークン化する過程で得られる構文単位を表現するもので、タグの始まりや終わり、そしてテキストといった違いを区別するために `enum class` を用いた `Type` を持たせています。開始タグや終了タグの場合にはそのタグ名を文字列として `name` に格納し、テキストノードの場合にはその内容を `data` に格納します。(タグに対応するデータとテキストに対応するデータが混在するため、両方の用途に対応できるような設計になっています。)

```cpp
#ifndef TOKENIZER_H
#define TOKENIZER_H

#include <string>
#include <vector>

// Token 型
struct Token {
    enum class Type { StartTag, EndTag, Text } type;
    std::string name; // タグ名を格納（StartTag / EndTag の場合）
    std::string data; // テキストノードの文字列（Text の場合）
};

std::vector<Token> tokenize_html(const std::string& input);

#endif // TOKENIZER_H
```

この `tokenizer.h` はインクルードガードを持ち、C++ 標準ライブラリの `string` と `vector` を使ってトークン列を扱うための宣言のみを含んでいます。HTML という長い文字列を与えられたときにトークナイザ関数 `tokenize_html` がそれを解釈し、タグやテキストを分解して `Token` のベクタを返す実装になっています。

次に `tokenizer.cpp` 側で実際のトークナイズ処理を定義しています。ここでは与えられた `input`（HTTP ボディ部の HTML）を最初から最後まで 1 文字ずつ走査し、タグの始まり・タグの終わり・テキストの区切りを認識しながらトークンを蓄積していきます。inputを逐次走査する単純なループ処理を行い、文字が `'<'` を示す場合にはタグの始まりとして処理を分岐し、それ以外の文字はすべてテキストとして一時的に用意した変数(`name`, `TextBuf`)に溜めていきます。

```cpp
#include <string>
#include <vector>
#include <optional>
#include <iostream>
#include <cctype>
#include "tokenizer.h"


// tokenize body
std::vector<Token> tokenize_html(const std::string& input) {
    std::vector<Token> out;
    std::string textBuf;
    std::string name; // 一時的にタグ名を格納

    const size_t N = input.size();
    size_t i = 0;
```

この冒頭部分ではまず戻り値としてトークン列を格納する `out` ベクタを準備し、テキストバッファ`name`とタグ名バッファ`TextBuf`として 2 つの文字列を初期化しています。`N` は入力文字列の長さを示し、`i` をインデックスとしてループを制御しています。ループは単純に `i < N` という条件で進み、各文字を順番に取り出しながら処理を進めます。

```cpp
    while (i < N) {
        char c = input[i];
        if (c != '<') {
            textBuf.push_back(c);
            ++i;
            continue;
        }
```

この部分では現在の文字が `'<'` でない場合、つまりタグの始まりではない通常の文字である場合にテキストバッファに追加しています。タグが始まる可能性のある `'<'` に遭遇するまでは、すべての文字をこの `textBuf` に積み上げ、その後タグに変わった瞬間にこれまでのテキストをひとまとまりのトークンとして確定します。

```cpp
        // '<' に遭遇 → テキストバッファをトークン化
        if (!textBuf.empty()) {
            out.push_back(Token{Token::Type::Text, "", textBuf});
        }
        textBuf.clear();
```

ここで、テキストバッファが空でない場合には `Text` タイプのトークンとしてこれを出力ベクタに追加しています。こうすることで複数の `<tag>` の合間に存在するテキストノードを個別のトークンとして扱うことができます。追加後にはバッファをクリアすることで、次のテキストノードを新たに収集する準備をしています。

```cpp
        // 終了タグの可能性判定
        if (i + 1 < N && input[i + 1] == '/') { // e.g. </div>
            i += 2; // '<' と '/' を読み飛ばす
            while (i < N) {
                if (input[i] == '>') {
                    ++i;
                    break;
                }
                name.push_back(input[i]);
                ++i;
            }
            out.push_back(Token{Token::Type::EndTag, name, ""});
            name.clear();
        } else { // 開始タグ
            ++i; // '<' を読み飛ばす
            while (i < N) {
                if (input[i] == '>') {
                    ++i;
                    break;
                }
                name.push_back(input[i]);
                ++i;
            }
            out.push_back(Token{Token::Type::StartTag, name, ""});
            name.clear();
        }
    }

    return out;
}
```

タグの処理に移った後は、まず `</` と続いているかどうかで終了タグか開始タグかを判定しています。終了タグであれば `</` の 2 文字を読み飛ばし、次の `>` までの文字をすべて `name` に代入します。`>` に到達するとループを抜けて終了タグトークンを出力し、タグ名バッファを`clear()`します。一方で開始タグの場合には `'<‘` の 1 文字を読み飛ばし、同様に `>` までの文字を`name`として代入します。こちらも代入後に `StartTag` としてトークンを生成し、バッファをクリアしています。(この処理により属性を含めたタグはすべてひと塊として名前に入ってしまいますが、一旦ここでは最小限の処理として妥協します。)

このトークナイザを通すと、例えば以下のような HTML を入力した場合、

```html
<html><body>Hello <b>World</b></body></html>
```

トークン列は次のようになります。

```
StartTag(html)
StartTag(body)
Text("Hello ")
StartTag(b)
Text("World")
EndTag(b)
EndTag(body)
EndTag(html)
```

このようにして HTML の構造をタグとテキストという意味ある単位に分解し、後続の DOM 構築処理へとつなげていくことができます。

上述した通り、この段階の実装では属性や特殊構文に全く対応しておらず、例えば `<img src="a.jpg">` のようなタグは `"img src=\"a.jpg\""` というタグ名のトークンになってしまいます。(これは後続の章で属性解析を導入する際に改善していきます。未定) また HTML コメントや `<!DOCTYPE>` のような宣言も未処理です。しかしここまでで、HTML の基本である << タグの始まり・タグの終わり・テキスト >> という最も重要な区切りを検出できるになりました。

次章では、このトークン列をもとに実際のノード構造である DOM ツリーを構築する方法について説明していきます。