# Day2-B: 標準入出力で「PC→(コンパイラ)→CPU→表示」を最小実装する（stdin→display_reg→stdout）

この章（第2章）の本質は、パソコン側で入力した数値を「処理系が扱いやすい形」に変換してCPUへ渡し、CPU側がその値を“表示（観測）できる形で出力する”ところまでのパイプラインを作ることです。実機ではUARTで1バイトを送ってドットマトリクスLEDに表示しますが、資料には「シミュレーションで実験する場合は、シリアル通信の代わりに標準入出力を経由してデータをやり取りし、コンパイラ出力をシミュレーションが読み、CPUの出力値をターミナルへ表示する」とあります。 ([Cosense][1])

ここではその方針に沿って、コンパイラ（C）とCPU側（SystemVerilog）を最小構成で接続します。今回のB案では、CPU側に `display_reg` を置き、入力された1バイト相当の値が“CPU内部状態として保持されている”ことを明確にします。

---

## 作るもの

コンパイラ `main.c` は、10進で入力された整数を2桁の16進文字列に変換して標準出力へ流します。資料でも `scanf("%d", &x)` で整数を読み、`printf("%02x\n", x)` で16進2桁表示できることが示されています。 ([Cosense][1])

CPU側 `sim.v`（ここではシミュレーション用トップ）は、標準入力から16進値を1つ読み取り、下位8bitを `display_reg` に入れて、その値を2桁16進で表示して終了します。資料にも「標準入力から1バイトを読み、標準出力にそのまま表示するだけ」とあり、ここは第3章以降で“本物のCPU”へ差し替える前提の最小構成になっています。 ([Cosense][1])

---

## ソースコード

### sim.v（CPU側：stdin→display_reg→stdout）

```systemverilog
module sim;
  int x;
  logic [7:0] display_reg;

  initial begin
    if ($fscanf(32'h8000_0000, "%x", x) == 1) begin
      display_reg = x[7:0];
      $display("%02x", display_reg);
    end
    $finish;
  end
endmodule
```

`$fscanf(32'h8000_0000, ...)` の `32'h8000_0000` は Icarus Verilog などで標準入力を指す慣習的な指定で、stdinから `scanf` 風に読み取れるようになります。 ([Qiita][2])
また `$fscanf` は「戻り値を捨てると怒られる」ことがあるので、今のように `== 1` でチェックする形が安全です。 ([Qiita][2])

### main.c（コンパイラ：10進→16進2桁）

```c
#include <stdio.h>

int main(void) {
    int x = 0;
    scanf("%d", &x);
    printf("%02x\n", x);
}
```

---

## ビルドと実行

Icarus Verilog を使うと、`iverilog` がコンパイラ、`vvp` が実行エンジンになります。 ([steveicarus.github.io][3])
（すでにあなたの環境では `vvp src/sim` が動いているので、`src/sim` は `iverilog` 済みの生成物だと思ってOKです。）

以下は「数値31を入力→コンパイラが `1f` を出力→CPU側が `1f` を表示」を1本のパイプで確認するコマンドです。

```sh
echo 31 | compiler/fmcc | vvp src/sim
```

期待される出力はこの形です。

```
1f
```

あなたが得た

```
1f
sim.sv:10: $finish called at 0 (1s)
```

も正常です。`$finish called ...` は Icarus/VVP が「$finish でシミュレーションが終了した」ことを表示しているだけで、失敗ではありません（実際に同様の表示が例として出ます）。 ([kofa.mmto.arizona.edu][4])

---

## 何が確認できたことになるか

この時点で確認できているのは、「人間が入力した10進整数」がコンパイラで「2桁16進のテキスト」に変換され、そのテキストをCPU側（シミュレーション）が読み取り、CPU内部の `display_reg` に保持し、最終的に同じ値を表示できていることです。資料が第2章で目標にしている「整数を1つ認識して16進数に変換し、（実機ならシリアル通信で）CPUへ送る」というパイプラインを、標準入出力で置き換えて成立させています。 ([Cosense][1])

---

## 次の章に向けたつなぎ（重要）

資料にも「第3章以降で、sim.sv と作成したCPUを接続する」と書かれています。 ([Cosense][1])
つまり今の `sim` は“CPUそのもの”というより、stdin/out でつなぐための薄い土台です。第3章で本物のCPUモジュールを作り始めたら、この `sim` を「テストベンチ（トップ）」として残し、`sim` の中で `cpu` をインスタンス化して接続していくと自然に拡張できます。

---

必要なら、このDay2-B教材に続く形で「第3章に入る直前の最小リファクタ（`cpu.sv` を切り出して `sim.sv` をTB化する）」まで、差分が最小になる形で教材文もそのまま書き起こします。

[1]: https://scrapbox.io/uchan/ComProcWorkshop%2F%E7%AC%AC2%E7%AB%A0%EF%BC%9A%E8%A1%A8%E7%A4%BA%E3%81%99%E3%82%8B%E6%95%B0%E5%80%A4%E3%82%92%E3%83%91%E3%82%BD%E3%82%B3%E3%83%B3%E3%81%8B%E3%82%89%E9%80%81%E3%82%8B "ComProcWorkshop/第2章：表示する数値をパソコンから送る - uchan"
[2]: https://qiita.com/mikecat_mixc/items/b8aadfc3053c49feaf18?utm_source=chatgpt.com "Verilog で競技プログラミングの問題を解いてみる #AtCoder"
[3]: https://steveicarus.github.io/iverilog/usage/getting_started.html?utm_source=chatgpt.com "Getting Started With Icarus Verilog"
[4]: https://kofa.mmto.arizona.edu/zynq/verilog/iverilog/first.html?utm_source=chatgpt.com "Icarus Verilog"
