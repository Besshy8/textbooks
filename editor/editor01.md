## Day01 準備

この章では、これから開発をする上での準備を行なっていきます。

まずRustについてですが、これは[The Book](https://doc.rust-jp.rs/book-ja/)がお勧めです. KCSのYouTube channelには
この[The bookを解説した動画（9時間)](https://www.youtube.com/watch?v=tw2WCjBTgRM)が上がっているのでそれをみるのがいいと思います。


次に環境構築をして、最初のエディタのコードを実行してみましょう。

まずはRustが入っていない人は以下のサイトにいって環境構築をしてください。

[https://rust-lang.org/ja/tools/install/](https://rust-lang.org/ja/tools/install/)

完了したら、ちゃんとRustが導入されたか確認してください。

```sh
rustc --version
cargo --version
```

次に作業用のディレクトリを作成しプロジェクトを作成します


```sh
cargo new mini_editor --bin
cd mini_editor
``` 

その後Cargo.tomlを作成して以下のようにします

```rust
[package]
name = "mini_editor"
version = "0.1.0"
edition = "2024"

[dependencies]
crossterm = "0.28"
```

これができたら以下のコードを貼り付けて実行してみてください。これが本書におけるVimライクエディタの最小実装です。


```rust
use std::{fs, io::{self, Write}};
use crossterm::{cursor, event::{self, Event, KeyCode, KeyEvent, KeyModifiers}, execute, terminal};

fn main() -> io::Result<()> {
    let mut out = io::stdout();
    terminal::enable_raw_mode()?;
    execute!(out, terminal::EnterAlternateScreen, cursor::Hide)?;

    let (mut x, mut y) = (0usize, 0usize);
    let mut buf: Vec<String> = vec![String::new()];

    loop {
        execute!(out, terminal::Clear(terminal::ClearType::All), cursor::MoveTo(0,0))?;
        for (i, line) in buf.iter().enumerate() {execute!(out, crossterm::style::Print(line), cursor::MoveTo(0,(i+1) as u16))?;}
        execute!(out, cursor::MoveTo(x as u16, y as u16))?;
        out.flush().ok();

        if let Event::Key(KeyEvent {code, modifiers, ..}) = event::read()? {
            match (code, modifiers) {
                (KeyCode::Esc, _) => break,
                (KeyCode::Char('s'), KeyModifiers::CONTROL) => { fs::write("out.txt", buf.join("\n")).ok();}
                (KeyCode::Enter, _) => {let tail = buf[y].split_off(x); buf.insert(y+1, tail); y+=1; x=0;}
                (KeyCode::Backspace, _) if x>0 => { x-=1; buf[y].remove(x);}
                (KeyCode::Backspace, _) if y>0 => { x = buf[y-1].len(); let cur = buf.remove(y); y-=1; buf[y].push_str(&cur);}
                (KeyCode::Char(c), _) if !modifiers.contains(KeyModifiers::CONTROL) => {buf[y].insert(x, c);x+=1;}
                _ => {}


            }
        }
    }
    execute!(out, cursor::Show, terminal::LeaveAlternateScreen)?;
    terminal::disable_raw_mode()?;
    Ok(())

}
```

保存したら以下のようにして実行します。

```sh
cargo run
```

するとエディタが起動すると思います。ここで何か文字を書いてctrl-sで保存を行うと、out.txtにそれが保存されます。
エディタを抜けるにはEscキーを押します。

ここまでが第一章です。この30行くらいのコードでこのようなエディタができるのは結構楽しいと感じたのではないでしょうか？
ここまではVimらしさはなくただのメモ帳ですが、少しずつ機能を追加しVimライクなものを作っていきましょう！

次回はこの30行の最初のエディタのソースコードの中身を解説していきます。