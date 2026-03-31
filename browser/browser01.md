# 画面描画と HTTP 通信

第 1 章では、自作ブラウザ の最初のステップとして、「自作 HTTP/1.1 クライアント」と「SDL を用いたウィンドウ表示」を組み合わせた、最小限のブラウザ実装について説明します。この段階のプログラムは HTML を描画しませんが、「HTTP でページを取得し、その `<title>` を取り出し、ウィンドウタイトルに反映する」という、ブラウザにとって本質的な処理の流れをすでに含んでいます。ここではソースコードを上から順に追いながら、それぞれがどの役割を持っているのかを技術的に整理していきます。

最初に、必要なヘッダファイルをインクルードしています。

```cpp
#include <SDL.h>
#include <string>
#include <iostream>
#include <sys/socket.h>
#include <netdb.h>
#include <unistd.h>
```

`SDL.h` は SDL2 のメインヘッダで、ウィンドウの生成、イベント処理、描画といった GUI 周りの機能を提供します。`<string>` と `<iostream>` は C++ 標準ライブラリであり、URL や HTTP メッセージを文字列として扱い、標準出力へのログ表示に使用します。`<sys/socket.h>`, `<netdb.h>`, `<unistd.h>` は POSIX ソケット関連の関数群（`socket`, `connect`, `recv`, `getaddrinfo`, `close` など）を利用するために必要なヘッダです。この組み合わせにより、本プログラムは「OS の TCP ソケットに直接接続し、その上で独自に HTTP/1.1 を話すクライアント」として振る舞うことができます。HTTP/1.1 のメッセージ構造や接続管理については、RFC 9112 に詳細が定義されています。

次に、URL を `http://host[:port]/path` という形に分解する `split_url` 関数を定義しています。この関数は、以降の HTTP リクエスト生成の前提となる部分です。

```cpp
static void split_url(const std::string& url,
                      std::string& host, std::string& port, std::string& path) {
    const std::string pfx = "http://";
    if (url.rfind(pfx, 0) != 0) {
        throw std::runtime_error("only http:// supported");
    }
    auto rest = url.substr(pfx.size());
    auto slash = rest.find('/');
    auto hostport = rest.substr(0, slash);
    path = (slash == std::string::npos) ? "/" : rest.substr(slash);
    auto colon = hostport.find(':');
    if (colon == std::string::npos) {
        host = hostport;
        port = "80";
    }
    else {
        host = hostport.substr(0, colon);
        port = hostport.substr(colon + 1);
    }
}
```

ここでは、対応スキームを `http://` のみに限定しています。`url.rfind(pfx, 0) != 0` のチェックにより、`https://` やその他のスキームが指定された場合は即座に `runtime_error` を送出し、この段階では TLS を扱わないことを明示しています。そのうえで、`http://` 以降を `rest` として取り出し、最初の `/` の位置でホスト部とパス部を分離します。さらにホスト部に `:` が含まれている場合は明示ポートとみなし、指定がない場合はデフォルトの `80` を使用します。この実装は URL 仕様の全てをカバーしてはいませんが、`http://example.com/` や `http://example.com:8080/path` といった基本的なケースを処理でき、本章の目的である「自作 HTTP クライアントで実サーバに接続する」ためには十分です。

次に、自作の HTTP/1.1 GET クライアントである `http11_get` を定義しています。この関数は指定された URL に接続し、HTTP/1.1 の GET リクエストを送信し、レスポンスボディを文字列として返します。

```cpp
static std::string http11_get(const std::string& url) {
    std::string host, port, path;
    split_url(url, host, port, path);
```

最初に `split_url` を呼び出して、ホスト名、ポート番号、パスを取得します。

```cpp
    addrinfo hints{};
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_family = AF_UNSPEC;
    addrinfo* res = nullptr;
    if (getaddrinfo(host.c_str(), port.c_str(), &hints, &res) != 0)
        throw std::runtime_error("getaddrinfo failed");
```

`getaddrinfo` はホスト名とサービス（ここではポート番号）から接続候補のアドレス情報を取得する標準 API です。ここでは TCP 通信のために `SOCK_STREAM` を指定し、`AF_UNSPEC` により IPv4/IPv6 のどちらも許容し、OS に最適なアドレスを選ばせる方針としています。

```cpp
    int fd = -1;
    for (auto r = res; r; r = r->ai_next) {
        fd = ::socket(r->ai_family, r->ai_socktype, r->ai_protocol);
        if (fd == -1) continue;
        if (::connect(fd, r->ai_addr, r->ai_addrlen) == 0) break;
        ::close(fd); fd = -1;
    }
    freeaddrinfo(res);
    if (fd == -1) throw std::runtime_error("connect failed");
```

このループは、得られたアドレス候補列に対して順番に `socket` と `connect` を試行し、初めて成功したものを採用する処理です。全ての候補への接続に失敗した場合は例外を送出します。このパターンは POSIX ソケットプログラミングにおける標準的な実装であり、実用的な HTTP クライアントと同様の手順になっています。

```cpp
    std::string req =
        "GET " + path + " HTTP/1.1\r\n"
        "Host: " + host + "\r\n"
        "Connection: close\r\n"
        "User-Agent: BeChromium/0.1\r\n"
        "Accept: */*\r\n\r\n";
    ::send(fd, req.data(), req.size(), 0);
```

ここで送信しているのは、HTTP/1.1 の形式に従った最小限の GET リクエストです。

- `GET {path} HTTP/1.1` はリクエストラインです。
- `Host` ヘッダは、HTTP/1.1 で必須とされる仮想ホスト識別用ヘッダです。
- `Connection: close` は、レスポンス送信後にサーバ側で接続を閉じることを要求します。本章では keep-alive を扱わないため、ボディ終端を「接続クローズ」で検出する前提にしています。
- `User-Agent` は識別用の任意文字列です。
- `Accept: */*` は、任意のメディアタイプを受け入れることを示す最低限の指定です。

改行には `\r\n` を使用し、ヘッダ部の終了には空行 `\r\n\r\n` を使用しており、HTTP/1.1 のメッセージ構造に適合しています。RFC 9112 ではこのフォーマットが正式に規定されています。

```cpp
    std::string resbuf;
    char buf[4096];
    ssize_t n;
    while ((n = ::recv(fd, buf, sizeof(buf), 0)) > 0) resbuf.append(buf, n);
    ::close(fd);
```

サーバからのレスポンスを `recv` で繰り返し読み取り、`resbuf` に追加していきます。`Connection: close` を指定しているため、サーバはレスポンス送信後に接続を閉じ、`recv` は 0 を返してループ終了となります。この実装では `Content-Length` や chunked transfer encoding を解釈していませんが、第 1 章では「まず 1 本のレスポンスを最後まで受信できること」を確認することを目的としています。

```cpp
    auto p = resbuf.find("\r\n\r\n");
    return (p == std::string::npos) ? resbuf : resbuf.substr(p + 4);
}
```

ここではレスポンス全体から、最初の `\r\n\r\n` を境界としてヘッダとボディを分離し、ボディ部分のみを呼び出し元へ返しています。`std::string::find` と `substr` による単純な分割ですが、HTTP メッセージの基本構造に沿った処理になっています。

次に、取得した HTML のボディから `<title>` 要素の内容を抽出する `extract_title` 関数です。

```cpp
static std::string extract_title(const std::string& body) {
    auto start = body.find("<title>");
    auto end = body.find("</title>");
    if (start == std::string::npos || end == std::string::npos)
        return "No Title";
    start += 7;
    return body.substr(start, end - start);
}
```

この関数は、最初に見つかった `<title>` と `</title>` の範囲を単純に切り出して返します。タグの大文字小文字、属性、改行、複数回出現などは考慮しておらず、あくまで学習用の暫定実装です。しかし、「自作の HTTP クライアントで取得した HTML から意味のある情報（ページタイトル）を取り出し、それを UI に反映する」という流れを確認するには十分です。後続の章では、ここを正式な HTML トークナイザと DOM ツリー構築処理に置き換えていきます。

最後に、`main` 関数では SDL によるウィンドウ生成とイベントループ、そして `R` キー押下時の HTTP リクエスト処理を実装しています。

```cpp
int main(int argc, char** argv) {
    std::string url = (argc >= 2) ? argv[1] : "http://example.com/";

    if (SDL_Init(SDL_INIT_VIDEO) != 0) {
        std::cerr << "SDL_Init: " << SDL_GetError() << "\n";
        return 1;
    }

    SDL_Window* win = SDL_CreateWindow(
        "BeChromium (step1: SDL + HTTP/1.1)",
        SDL_WINDOWPOS_CENTERED, SDL_WINDOWPOS_CENTERED,
        800, 600, SDL_WINDOW_SHOWN);
    SDL_Renderer* ren = SDL_CreateRenderer(win, -1, 0);

    std::cout << "Press R to GET: " << url << "\nEsc or close window to quit.\n";
```

コマンドライン引数で URL が指定されていればそれを使用し、指定がなければ `http://example.com/` を既定値とします。`SDL_Init(SDL_INIT_VIDEO)` によりビデオサブシステムを初期化し、`SDL_CreateWindow` でウィンドウを、`SDL_CreateRenderer` で描画コンテキストを生成します。これらは SDL2 の基本的な初期化手順であり、公式ドキュメントやチュートリアルでも同様のパターンが紹介されています。

```cpp
    bool running = true;
    while (running) {
        SDL_Event e;
        while (SDL_PollEvent(&e)) {
            if (e.type == SDL_QUIT) running = false;
            if (e.type == SDL_KEYDOWN) {
                if (e.key.keysym.sym == SDLK_ESCAPE) running = false;
                if (e.key.keysym.sym == SDLK_r) {
                    try {
                        auto body = http11_get(url);
                        std::string title = extract_title(body);
                        std::cout << "Body size: " << body.size() << " bytes\n";
                        std::cout << "Title: " << title << "\n";
                        SDL_SetWindowTitle(win, title.c_str());
                    } catch (const std::exception& ex) {
                        std::cerr << "Error: " << ex.what() << "\n";
                        SDL_SetWindowTitle(win, "BeChromium - error");
                    }
                }
            }
        }
        SDL_SetRenderDrawColor(ren, 250, 250, 250, 255);
        SDL_RenderClear(ren);
        SDL_RenderPresent(ren);
    }
```

このループは、SDL のイベントキューから入力やウィンドウ操作を取得し、アプリケーションを継続または終了するかを判断します。`SDL_QUIT`（ウィンドウのクローズボタン）または `Esc` キーで終了フラグを立てます。`R` キーが押された場合には、`http11_get` で指定 URL からレスポンスボディを取得し、`extract_title` でタイトルを抽出し、そのサイズとタイトル文字列を標準出力に表示したうえで、`SDL_SetWindowTitle` によりウィンドウタイトルを書き換えます。例外発生時はエラー内容を出力し、タイトルを `"BeChromium - error"` としてエラー状態を明示します。この処理により、「ユーザー操作 → HTTP リクエスト → レスポンス解析 → UI 反映」というブラウザの基本的な制御フローを確認できます。

```cpp
    SDL_DestroyRenderer(ren);
    SDL_DestroyWindow(win);
    SDL_Quit();
    return 0;
}
```

最後に、作成したレンダラとウィンドウを解放し、`SDL_Quit` を呼び出して SDL のリソースをクリーンアップしてから終了します。

第 1 章の実装は機能としては小さいですが、すでに以下の要素を含んでいます。

- 独自実装による HTTP/1.1 GET リクエスト送信とレスポンス受信
- レスポンスからボディを抽出し、HTML の一部（`<title>`）を解析して利用する処理
- SDL2 によるウィンドウ生成とイベントループ、およびユーザー操作に応じた UI の更新

以降の章では、このコードを土台として、Transfer-Encoding や gzip 対応、ステータスコードとヘッダの扱い、HTML トークナイザと DOM 構築、CSS によるスタイル適用、レイアウト計算、Skia と HarfBuzz による描画、QuickJS による JavaScript 実行、キャッシュ戦略、Cookie 管理、Web セキュリティ機構、さらにはマルチスレッド・GPU を利用した高速化へと段階的に拡張していきます。第 1 章の理解は、それらすべての基盤となります。
