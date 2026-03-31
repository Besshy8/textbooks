
# DOM ツリー構築：トークン列からノード構造を作る

第 3 章では、前章で作成した HTML トークナイザを土台として、実際にブラウザ内部で使われる **DOM（Document Object Model）ツリー** を自作します。トークナイザによって HTML はすでに「開始タグ・終了タグ・テキスト」という意味のある単位に分解されていますが、このトークン列はまだ一次元の配列にすぎません。HTML は、タグが入れ子になった **階層構造** で情報を管理します。この章では、その階層構造を C++ のデータ構造として表現し、トークン列から木構造を組み立てる処理を実装します。

DOM ツリーとは、HTML 文書を「ノードの木」として表現したものです。例えば `<div><p>Hello</p></div>` という HTML は、「div ノードの子として p ノードがあり、その中にテキストノードがある」という関係を持ちます。このような親子関係を表現するために、まずは DOM ノードの構造を定義します。

(ここに図を挿入)

---

## DOM ノードのデータ構造

今回はDOM ノードを次のような構造体で表します。

```cpp
struct DomTree {
    Token element;
    std::vector<std::unique_ptr<DomTree>> children;
};
```

各ノードは 1 つの `Token` を持ち、それに対応する子ノードを `children` に保持します。`children` が `vector` になっているのは、HTML の要素が複数の子要素やテキストノードを持つことがあるためです。(よって木はn分技の構造を持ちます。)　`unique_ptr` を用いることで、DOM ツリー全体が所有権を持つ安全な木構造になります。（?）

---

## DOM 構築の基本方針

トークン列から DOM ツリーを作るためには、「今どのノードの中にいるか」を常に把握する必要があります。開始タグが現れたら新しい子ノードを作ってそこに移動し、終了タグが現れたら親ノードに戻ります。この「戻る場所」を管理するために、親ノードのポインタを格納した**スタック**を使います。

処理の流れを簡単にまとめると、次のようになります。

* StartTag
  → 現在のノードの子として新しいノードを作り、そこに移動する
* EndTag
  → 現在のノードを閉じ、親ノードに戻る
* Text
  → 現在のノードの子としてテキストノードを追加する（移動はしない）

この方針に従って、DOM 構築関数を実装します。

---

## DOM ツリー構築関数

以下が、トークン列から DOM ツリーを構築する関数です。

```cpp
DomTree* make_dom_tree(const std::vector<Token>& tokens) {
    DomTree* root = new DomTree{};
    root->element = Token{Token::Type::Top, "", ""};

    DomTree* dom_p = root;
    std::vector<DomTree*> node_stack;

    const size_t N = tokens.size();
    size_t i = 0;

    while (i < N) {
        if (tokens[i].type == Token::Type::StartTag) {
            dom_p->children.push_back(std::make_unique<DomTree>());
            DomTree* child = dom_p->children.back().get();
            child->element = tokens[i];

            node_stack.push_back(dom_p); // 親を保存
            dom_p = child;               // 子へ移動
            ++i;
        } else if (tokens[i].type == Token::Type::EndTag) {
            dom_p = node_stack.back();   // 親に戻る
            node_stack.pop_back();
            ++i;
        } else {
            // Text ノード
            dom_p->children.push_back(std::make_unique<DomTree>());
            DomTree* child = dom_p->children.back().get();
            child->element = tokens[i];
            ++i;
        }
    }

    return root;
}
```

最初にルートノードとして `Top` ノードを作成します。`dom_p` は「現在注目している DOM ノード」を指すポインタで、処理中に上下に移動します。

開始タグに遭遇した場合、新しい DOM ノードを現在のノードの子として追加し、そのノードに移動します。その際、元のノードのポインタを親ノードとして    `node_stack` に保存しておくことで、後で終了タグが来たときに戻れるようにしています。

終了タグの場合は、対応する要素が閉じられたことを意味するため、スタックの一番上に保存されている親ノードに戻ります。(ここでの実装は「HTML が正しい構造である」と仮定した最低限の実装になっています。)

テキストノードは要素の子として追加されますが、要素の中に留まるため、`dom_p` は更新しません。

以上がDOMツリー構築関数の概略ですが、以下でもう少し細かくコードを確認していきます。


了解です。
前章（day2）の説明トーンを保ちつつ、**コードを意味のかたまりごとに分割し、処理の意図が追える形**に書き直します。
以下はそのまま教材に差し替えられる文章です。

---

## DOM ツリー構築処理の詳細

ここからは、トークン列から DOM ツリーを組み立てる関数 `make_dom_tree` の中身を、処理の流れに沿って段階的に見ていきます。コード全体は一つの関数になっていて、「初期化」「現在位置の管理」「トークンごとの分岐処理」という複数の役割に分かれています。

---

### ルートノードと初期状態の準備

まず最初に、DOM ツリーの起点となるルートノードを作成します。

```cpp
DomTree* root = new DomTree{};
root->element = Token{Token::Type::Top, "", ""};
```

これはDOMツリーの根に当たるノードに対するポインタでこれを関数の戻り値として返します・

続いて、現在注目しているノードを指すポインタと、親ノードを保存するためのスタックを初期化します。

```cpp
DomTree* dom_p = root;
std::vector<DomTree*> node_stack;
```

`dom_p` は「今どの DOM ノードの中にいるか」を表すポインタです。DOM 構築中はこのポインタが子へ降りたり、親へ戻ったりしながらツリー全体を形作っていきます。`node_stack` は、その際に「戻る場所」を記憶しておくために親ノードのポインタを格納する配列です。今回はスタックというデータ構造で実装しています。机の上に本を積んで上から取っていくようなデータ構造です。(LIFO)

---

### 開始タグを処理する場合

トークンが開始タグであった場合、新しい DOM ノードを現在のノードの子として追加し、その子ノードに移動します。

```cpp
if (tokens[i].type == Token::Type::StartTag) {
    dom_p->children.push_back(std::make_unique<DomTree>());
    DomTree* child = dom_p->children.back().get();
    child->element = tokens[i];
```

ここではまず `children` に新しい `DomTree` を追加し、その直後に `back().get()` を使って生ポインタを取得しています。このポインタが、今作ったばかりの子ノードを指します。そこに現在のトークン（開始タグ）を格納することで、DOM ノードとしての情報を与えます。

次に、現在のノードをスタックに保存し、処理の位置を子ノードへと移します。

```cpp
    node_stack.push_back(dom_p); // 親を保存
    dom_p = child;               // 子へ移動
    ++i;
}
```

先に親をスタックに積んでから子へ移動することで、後から対応する終了タグが現れた際に、単にスタックの末尾を代入するだけで正しく親ノードへ戻ることができます。

---

### 終了タグを処理する場合

終了タグは「現在の要素が終わった」ことを意味します。そのため、新しいノードを作ることはせず、単に親ノードへ戻ります。

```cpp
} else if (tokens[i].type == Token::Type::EndTag) {
    dom_p = node_stack.back();   // 親に戻る
    node_stack.pop_back();
    ++i;
}
```

ここでは、スタックの一番上に保存されているノードを取り出し、それを新しい `dom_p` としています。これにより、開始タグで潜った階層から 1 段上に戻ることができます。(この実装ではタグ名の一致チェックは行っていません。HTML が正しい構造であると仮定して木構造を復元していますが実用には耐えないパターンのhtmlを渡されることもあります。)

---

### テキストノードを処理する場合

最後に、トークンがテキストであった場合の処理です。

```cpp
} else {
    dom_p->children.push_back(std::make_unique<DomTree>());
    DomTree* child = dom_p->children.back().get();
    child->element = tokens[i];
    ++i;
}
```

テキストノードも DOM ノードとしては独立した存在なので、開始タグと同様に `children` に追加します。ただし、テキストは要素の「中身」であり、子要素のように入れ子構造を作るものではありません。そのため、ここでは `dom_p` を更新せず、現在の要素の中に留まったまま処理を続けます。

---

### 処理の終了とルートの返却

すべてのトークンを処理し終えたら、最初に作成したルートノードを返します。

```cpp
return root;
```

DOM ツリーの実体はこの `root` ノード以下にすべてぶら下がっているため、呼び出し側ではこのポインタを起点としてツリー全体を扱うことができます。

---

## DOM ツリーの確認（デバッグ表示）

構築された DOM ツリーが正しいかどうかを確認するために、再帰的に木構造を表示する関数を用意します。

```cpp
void print_dom_tree(const DomTree* node, int depth = 0) {
    for (int i = 0; i < depth; ++i) {
        std::cout << "  ";
    }

    switch (node->element.type) {
        case Token::Type::Top:
            std::cout << "Top\n";
            break;
        case Token::Type::StartTag:
            std::cout << "<" << node->element.name << ">\n";
            break;
        case Token::Type::Text:
            std::cout << "\"" << node->element.data << "\"\n";
            break;
        default:
            break;
    }

    for (const auto& child : node->children) {
        print_dom_tree(child.get(), depth + 1);
    }
}
```

この関数では、ノードの深さに応じてインデントを付けながら表示することで、親子関係を視覚的に確認できます。再帰呼び出しが自然に成立していること自体が、DOM が「木構造」として正しく構築されている証拠でもあります。

---

## 動作確認

以下の `main` 関数で、トークナイズから DOM 構築、表示までを一通り実行してみましょう。

```cpp
int main() {
    std::string body =
        "<body><div><p>Hello <b>world</b></p>"
        "<p>Second paragraph.</p></div></body>";

    auto tokens = tokenize_minimal_html(body);
    DomTree* root = make_dom_tree(tokens);

    std::cout << "=== DOM Tree ===\n";
    print_dom_tree(root);

    return 0;
}
```

このプログラムを実行すると、HTML の入れ子構造に対応した DOM ツリーがインデント付きで表示されます。兄弟ノードや親子関係が正しく表現されていれば、DOM 構築は成功です。

---

## まとめ

この章では、トークナイザによって得られた一次元のトークン列を、階層構造を持つ DOM ツリーへと変換しました。スタックを使って「今どのノードにいるか」を管理することで、開始タグ・終了タグ・テキストという単純な情報からn分岐の木構造を組み立てることができます。

この最小 DOM 実装では、属性解析やタグ名の整合性チェックなどはまだ行っていません。よってcssのclassが書かれたものや壊れたhtmlが送られてきた場合は壊れます。httpで送られてきた多種多様なhtmlをうまくハンドリングして毎回正しくDOMツリーに変換することがブラウザの一大トピックと言えると思います。(これを元に皆さんも`make_dom_tree`関数を拡張してみてください。)