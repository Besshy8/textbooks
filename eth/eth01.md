## Day01 準備

この章では、これから開発をする上での準備を行なっていきます。本書はRustを用いて実装を行います。

まずRustについてですが、これは[The Book](https://doc.rust-jp.rs/book-ja/)がお勧めです. KCSのYouTube channelには
このThe bookを解説した動画（9時間）が上がっているのでそれをみるのがいいと思います。


次に環境構築をして、最初のブロックチェーンコードを実行してみましょう。ここではPoWを実践するコードを書いてみます。

まずはRustが入っていない人は以下のサイトにいって環境構築をしてください。

[https://rust-lang.org/ja/tools/install/](https://rust-lang.org/ja/tools/install/)

完了したら、ちゃんとRustが導入されたか確認してください。

```sh
rustc --version
cargo --version
```

次に作業用のディレクトリを作成しプロジェクトを作成します


```sh
cargo new minichain --bin
cd minichain
``` 

その後Cargo.tomlを作成して以下のようにします

```rust
[package]
name = "minichain"
version = "0.1.0"
edition = "2024"

[dependencies]
sha2 = "0.10"
```

これができたら以下のコードを貼り付けて実行してみてください。これが本書におけるブロックチェーン(PoW)の最小実装です。


```rust
use sha2::{Digest, Sha256};

fn h(s: &str) -> String {
    format!("{:x}", Sha256::digest(s.as_bytes()))
}

#[derive(Debug)]
struct Block {
    prev_hash: String,
    data: String,
    nonce: u64,
    hash: String,
}

fn mine(prev: &str, data: &str, difficulty: usize) -> Block {
    let target = "0".repeat(difficulty);
    let mut nonce = 0;
    loop {
        let hash = h(&format!("{prev}{data}{nonce}"));
        if hash.starts_with(&target) {
            return Block {
                prev_hash: prev.into(),
                data: data.into(),
                nonce,
                hash,
            };
        }
        nonce += 1;
    }
}

fn valid(chain: &[Block], difficulty: usize) -> bool {
    let target = "0".repeat(difficulty);
    for i in 0..chain.len() {
        let b = &chain[i];
        if h(&format!("{}{}{}", b.prev_hash, b.data, b.nonce)) != b.hash {
            return false;
        }
        if !b.hash.starts_with(&target) {
            return false;
        }
        if i == 0 {
            if b.prev_hash != "0".repeat(64) {
                return false;
            }
        } else if b.prev_hash != chain[i - 1].hash {
            return false;
        }
    }
    true
}

fn main() {
    let difficulty = 3;
    let mut chain = vec![mine(&"0".repeat(64), "genesis", difficulty)];

    let prev = chain.last().unwrap().hash.clone();
    chain.push(mine(&prev, "hello", difficulty));

    let prev = chain.last().unwrap().hash.clone();
    chain.push(mine(&prev, "world", difficulty));

    println!("valid? {}", valid(&chain, difficulty));
}

```

保存したら以下のようにして実行します。

```sh
cargo run
```

以下のような出力が出れば成功です。
```sh
valid? true
```
このコードは、非常に簡易的なPoWをしてくれるソースコードです。具体的な概念は次の章から話しますが、ここでいうPoWとは「0がdiffuculy個並ぶまでサイコロをふり、もしそれが揃った乱数が出たらそこでPoW完了」というものです。これだけ聞くとなんだそれだけかというふうに思うかも知れませんが、実際にそれでPoWを検証しています。


試しのこのソースコードの
```sh
let difficulty = 3;
```
の部分を変えてみてください。```difficulty = 5```くらいまでは現実的な実行時間で動くと思いますが、それより大きくすると難しくなることがわかります。

次章は、このPoWのコードについて解説をしていこうと思います。