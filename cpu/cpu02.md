# Day02: 加減算できる“命令列コンパイラ”と“最小CPU”をつなぐ（stdin→命令列→CPU実行→stdout）

Day01では、パソコン側で入力した数値を16進に整形し、その文字列をCPU側（シミュレーション）が標準入力から読み取って表示するという最小のパイプラインを作りました。Day02ではこの流れを一段だけ本物のCPUに近づけて、入力を「単なる1バイト」ではなく「命令列（機械語の列）」にします。元のワークショップ第3章では、MOV/ADD/OUTという最小命令セットを決めて、式を命令列へ落とすコンパイラと、その命令列を実行するCPUを接続します。Day02も同じことを、UARTやLEDの代わりに標準入出力で完結させます。Icarus Verilog（vvp）では、`$fscanf` の“ファイル”として `'h8000_0000` を指定すると標準入力を読むことができます。 ([Qiita][1]) ([steveicarus.github.io][2])

以下では、例えば `4+5-2` を入力したときに、コンパイラが命令列（`0104`, `0305`, `03fe`, `0200`）を出力し、その命令列をCPUが順に解釈して実行し、OUT命令でCPUが最終結果 `07` を表示できるようにします。

---

## ISAの約束（このDayで決める「機械語⇔動作」）

命令は16bit固定長で、上位8bitをopcode(演算を表す)、下位8bitを即値（imm）として扱います。opcodeが `01` なら `reg0 = imm`（MOV）、`03` なら `reg0 = reg0 + imm`（ADD）、`02` なら reg0 を出力（OUT）です。減算はSUB命令を用意せず、`a - b` を `a + (-b)` にして、`-b` を8bitの2の補数としてADDの即値に入れる、という方針で進めます（例えば`-2` は 8bitでは `0xfe` になります）。

---

## コンパイラ（C）：式を読んで命令列を出す

ます、加算と減算を受け取って、それを機械語に変換するコンパイラを実装します。

```c
static int skip_spaces(void) {
    int c;
    while ((c = getchar()) != EOF) {
        if (!isspace(c)) return c;
    }
    return EOF;
}
```

`skip_spaces` は、入力ストリームから空白（スペース・改行など）を読み飛ばして、次に現れた「意味のある1文字」を返します。式を `1+2` と書いても `1 + 2` と書いても同じように扱いたいので、こういう関数を最初に用意しておきます。

### 数字列を読む：10進整数の読み取り

```c
static int scan_int(int first_c, int *out) {
    int x = 0;
    int c = first_c;
    if (!isdigit(c)) return 0;

    while (isdigit(c)) {
        x = x * 10 + (c - '0');
        c = getchar();
    }
    if (c != EOF) ungetc(c, stdin);
    *out = x;
    return 1;
}
```

`scan_int` は「すでに読み込んだ最初の1文字（`first_c`）が数字である」という前提で、連続する数字を読み取って10進整数に変換します。数字以外の文字が出た時点で、その文字は次の処理（演算子の読み取りなど）に使うので `ungetc` でストリームに戻します。戻り値は「整数を1つ読めたかどうか」で、読めたら1、読めなければ0を返します。

### 演算子を読む：`+` / `-` が来る限り続ける

```c
static int scan_op_or_eof(char *out_op) {
    int c = skip_spaces();
    if (c == EOF) return 0;
    if (c == '+' || c == '-') { *out_op = (char)c; return 1; }
    ungetc(c, stdin);
    return 0;
}
```

`scan_op_or_eof` は、次に `+` か `-` が来るならそれを返し、そうでなければ「もう式が終わった」とみなして0を返します。(`+`/`-` 以外の文字に遭遇したらエラーにせず終端扱いにしています。) まず「命令列が出てCPUが動く」ことが目的なので、この段階では入力の厳密なエラーチェックは後回しにしています。

### 命令列を出す本体：最初にMOV、以後はADD、最後にOUT

```c
int main(void) {
    int c = skip_spaces();
    if (c == EOF) return 0;

    int x0 = 0;
    if (!scan_int(c, &x0)) return 0;

    // MOV xx (01xx)
    printf("01%02x\n", (uint8_t)x0);

    for (;;) {
        char op;
        if (!scan_op_or_eof(&op)) break;

        int c2 = skip_spaces();
        if (c2 == EOF) break;

        int x = 0;
        if (!scan_int(c2, &x)) break;

        int signed_val = (op == '-') ? -x : x;

        // ADD xx (03xx)  ※負数は2の補数で8bit化
        printf("03%02x\n", (uint8_t)signed_val);
    }

    // OUT (0200)
    printf("0200\n");
    return 0;
}
```

`main` 関数は「最初の数を読んでMOVを出す」「その後に `+n` や `-n` が続く限りADDを出す」「最後にOUTを出す」という一直線の構造になっています。`-n` を減算命令にせず `ADD (-n)` にするために、`signed_val` を負にしてから `uint8_t` にキャストしています。Cのキャストで8bitに丸めた結果が2の補数表現になるので、`-2` は `0xfe` として出力され、CPU側は単に「8bitを加算する」だけで減算相当の結果が得られます。

---

## CPU（Verilog）：命令列を読んで reg0 を更新し、OUTで表示する

次に、機械語を受け取ったCPUがどのように演算を行うかを決めるCPU側のコード(verilogのコード)を書きます。基本的には
自身でレジスタを定義し、そこに受け取った即値を足すという操作を加えます。(+はすでに用意されていて、自身で加算回路を組むということはしません。)

### CPUの状態（レジスタ）を宣言する

```verilog
module sim;
  integer insn_i;          // $fscanf の受け取り用（32bit相当）
  reg [15:0] insn;         // 16bit命令
  reg [7:0]  reg0;         // CPUのレジスタ（8bit）
  reg [7:0]  display_reg;  // 表示用レジスタ（8bit）
```

`reg0` は計算結果を保持するCPU内部レジスタで、`display_reg` はOUT命令のときに出力値を置くレジスタです。`insn_i` は `$fscanf` の受け取り先で、そこから下位16bitを `insn` として切り出して命令として扱います。

### stdinから命令（16進）を繰り返し読み取る

```verilog
  initial begin : RUN
    reg0 = 8'h00;
    display_reg = 8'h00;

    // stdin から 16進数を1個ずつ読む（例: 0104 / 0305 / 0200）
    while ($fscanf(32'h8000_0000, "%x", insn_i) == 1) begin
      insn = insn_i[15:0];

      // 終了コード（任意）
      if (insn == 16'hffff)
        disable RUN;
```

このループは「標準入力から16進数を1個読む」ことを繰り返しています。verilogでは、`32'h8000_0000` を `$fscanf` の対象にすると標準入力を読むことができます。 ([Qiita][1]) 戻り値が1なら `insn_i` に1個読めたので続行し、EOFなどで読めなくなったらループが終わります。(VerilogにはCの `break` がないため、名前付きブロック `RUN` を作って `disable RUN;` で抜ける書き方を使っています。この“disableで名前付きブロックを終わらせる”という説明は、Verilogの制御フロー解説でも触れられています。 ([ASIC World][3]) )

### opcodeで命令を振り分けて実行する（デコード＋実行）

```verilog
      case (insn[15:8])
        8'h01: begin
          // MOV xx : reg0 = xx
          reg0 = insn[7:0];
        end

        8'h03: begin
          // ADD xx : reg0 += xx
          reg0 = reg0 + insn[7:0];
        end

        8'h02: begin
          // OUT : reg0 を表示
          display_reg = reg0;
          $display("%02x", display_reg);
        end

        default: begin
        end
      endcase
    end

    $finish;
  end
endmodule
```

ここがCPUの本体です。`insn[15:8]`（上位8bit）をopcodeとして見て分岐し、それぞれの命令の意味を実行します。MOV命令は `reg0` に即値を代入し、ADD命令は `reg0` に即値を加算します。OUT命令は `reg0` の値を `display_reg` に移し、`$display` で16進2桁表示します。実機であればこのOUTはLEDやUART送信に接続されますが、この教材では実機を想定していないので“出力＝stdout”にし、 `$display` で標準出力させます。

---

## ビルドと実行

まずコンパイラを clang でビルドし、次に `sim.v` を `iverilog` でビルドします。

```sh
clang -O2 -Wall -Wextra -o compiler/fmcc compiler/main.c
iverilog -o src/sim src/sim.v
```

最後に、式を `fmcc` に渡して命令列を作り、その命令列をそのまま `vvp` にパイプします。

```sh
echo "4+5-2" | compiler/fmcc | vvp src/sim
```

このとき `fmcc` が出した `0104` `0305` `03fe` `0200` が `vvp` の標準入力へパイプされ、CPUがそれを1命令ずつ読んで実行し、OUTのタイミングで `07` を表示します。

---

## まとめ

Day02では、加算・減算を機械語に翻訳するコンパイラ(C)とそれを実行するCPU(verilog)を実装しました。基本的にはこのように、
プログラミング言語をコンパイラが機械語に変換して、その機械語をCPUがCPU独自の内部実装を使って実行します。どのレジスタに
計算の結果を格納するかなど、単に加算・減算をするだけでもCPUによって違いを出すことができることがなんとなくわかったかと思います。例えば、今のコードを

```verilog
reg [31:0] v0;

case (insn[15:8])
  8'h10: begin 
    v0[7:0]   = v0[7:0]   + insn[7:0];
    v0[15:8]  = v0[15:8]  + insn[7:0];
    v0[23:16] = v0[23:16] + insn[7:0];
    v0[31:24] = v0[31:24] + insn[7:0];
  end
endcase
```

みたいにしたとすると、10XXみたいな機械語をコンパイラが吐くように実装すれば、簡易版のSIMD(ベクトル命令)のようなものを作ることもできます。このようにCPUの内部の実装は「マイクロアーキテクチャ」と呼ばれ、これはCPUによって異なります。これ以外にも1クロックに何個の命令を入れるか、パイプライン方式にするかなど、CPU設計にはいろいろな自由度があります。

この時点で、ある程度CPUを自身の手でカスタマイズすることができる自由度が出てきましたが、一旦次回は「乗算」を実装してみたいと思います。


[1]: https://qiita.com/mikecat_mixc/items/b8aadfc3053c49feaf18?utm_source=chatgpt.com "Verilog で競技プログラミングの問題を解いてみる #AtCoder"
[2]: https://steveicarus.github.io/iverilog/usage/getting_started.html?utm_source=chatgpt.com "Getting Started With Icarus Verilog"
[3]: https://www.asic-world.com/systemverilog/procedure_ctrl2.html?utm_source=chatgpt.com "Procedural Statements And Control Flow Part-II"
