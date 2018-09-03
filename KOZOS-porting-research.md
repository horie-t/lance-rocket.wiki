# KOZOSのRISC-Vへの移植調査メモ

## 割込み仕様のH8/3069FとRISC-Vの比較

|  | H8/3069F | RISC-V |
|--|----------|--------|
| 電源投入時のプログラム・カウンタ | リセットの割込み(割込み番号 0)が入った時は、ベクタ・アドレス0x000000にセットされているアドレス(ジャンプ先)にジャンプする。| PCレジスタは、実装依存の値にセットすればよい。(RISC-V仕様書 Vol. II, 3.3 Reset参照) Freedom E300(およびTinyLance)では、0x10000にジャンプする。(文書化されていない?) |
| その他割込みベクタ | リセットの割込みを含めて、 0x000000 - 0x0000FF が割込みベクタの位置になっている。ハードで固定なので、位置の変更はできない。 | mtvecレジスタで、割込みベクタの開始アドレスを設定する。実装によっては、ハード固定でもよい。Freedom E300では、ユーザーが書き換え可能である。 |

## RISC-Vの割込み仕様 詳細

### 電源投入時のプログラム・カウンタ(リセット・ベクタ)

ベクタといっても、エントリは1つだけ。

PCレジスタは、実装依存の値にセットすればよい。(RISC-V仕様書 Vol. II, 3.3 Reset参照) Freedom E300(およびTinyLance)では、0x10000にジャンプする。(文書化されていない?)

### その他割込みベクタ

mtvecレジスタで、割込みベクタの開始アドレスを設定する。実装によっては、ハード固定でもよい。Freedom E300では、ユーザーが書き換え可能である。ただし、128バイトでアライメントを取る事。

mtvecレジスタのビットは以下のように割り当てられており、下位2ビットは、モード設定フィールドとなっている。(RISC-V仕様書 Vol. II, 3.1.12 Machine Trap-Vector Base-Address Register(mtvec)参照)

```
  31   	   	       2 1    0
 +------------------+------+
 | BASE	       	    | MODE |
 +------------------+------+
```

MODEが0の時は、全ての割込み時にBASEのアドレスを参照して、そこに設定されているアドレスにジャンプする。
MODEが1の時は、BASE + 4 * cause のアドレスを参照しジャンプする。

causeの値の仕様は、mcause レジスタの仕様を参照の事。(RISC-V仕様書 Vol. II, 3.1.20 Machine Cause Register(mcause)参照)

mcauseの値は、外部割込みは全て11に、タイマー割込みは7になる。

Freedom E300での外部割込みの詳細の制御は、Platform-Level Interrupt Controller(PLIC)で制御する。(『[SiFive E31 Core Complex Manual](https://www.sifive.com/documentation/risc-v-core/e31-risc-v-core-ip-manual/)』 の「7 Platform-Level Interrupt Controller(PLIC)」参照)

外部割込みのペンディング状態の確認は、pendingXレジスタを参照する。(「7.4 Interruput Pending Bits」参照) 

TinyLanceの場合、割込みは以下のようになっている。(Feedom E300からモジュールを削除しているので割込みは少ない)

```
Interrupt map (1 harts 35 interrupts):
  [1, 2] => aon
  [3, 3] => uart_0
  [4, 35] => gpio_0
```

上記は、make を verilogターゲットで実行した時に表示されるログ。

UARTの場合は、Interrupt 3 Pendingのビットをチェックすればよい。受信、送信の区別は、『[SiFive E300 Platform Reference Manual](https://www.sifive.com/documentation/freedom-soc/freedom-e300-platform-reference-manual/)』の「Chapter 12 Universal Asyncronous Receiver/Transmitter(UART)」の ip レジスタを参照する。

Freedom E300の場合、割込みが発生するのは、rxcnt、txcntで設定したwatermark(水位線)の閾値を、それぞれ、超えた、下がった場合にのみ発生する。(H8/3069Fと違う)

## KOZOSでの割込みハンドラの実装のH8/3069F版とRISC-V版の比較

|  | H8/3069F | RISC-V |
|--|----------|--------|
| 割込みベクタのメモリ配置 | フラッシュROM | RAM |
| 割込みハンドラ | ブート・ローダ | OS |
| 割込み処理の実体 | ブート・ローダにあるハンドラが、RAM上のKOZOS用の割込みベクタ(ソフトウェア割込みベクタと呼んでいる)を見てハンドラを呼び出す | 割込みベクタで設定されているアドレスのハンドラで処理 |

よって、OS側で割込み処理の全てが可能なので、ブート・ローダの修正は不要。

## KOZOSの割込みの種類

以下の3種類をサポート

* ソフトウェア・エラー
* システム・コール
* シリアル・割込み


