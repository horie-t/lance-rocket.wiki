# Lance Rocket wikiへようこそ!

## KOZOS on RISC-V

[kozos](https://github.com/horie-t/lance-rocket/tree/kozos) ブランチにて、KOZOSをTinyLanceに移植中です。

以下、移植作業メモ

### 0thステップ

『[12ステップで作る組込みOS自作入門](https://www.amazon.co.jp/dp/4877832394/)』には存在しないステップだけど…

Freedom E300を他のFPGAボードに移植するのは、そこそこ難易度が高いので、余計なもの(SPI Flushメモリ用モジュールとか)を取っ払ったTinyLanceを作る。

Freedom E300から以下のものを削除。

* SPI,SPIFlashモジュール  
ArtyからNexys4 DDRに移植する時の最難関だった。IntelのFPGAに移植する時も苦戦しそう。
* I2Cモジュール  
勉強用には不要かな。
* PWMモジュール  
モーターとかを繋ぎたくなったら必要だけど、上位モデルのBaby Lanceを使う事にする。
* Debugモジュール  
『[12ステップで作る組込みOS自作入門](https://www.amazon.co.jp/dp/4877832394/)』では、デバッガは使っていないので削除。

Freedom E300をNexys4 DDRに移植する時につけた7セグメントLEDもいらないだろうし、UARTもGPIOとの接続を切って独立させてGPIOを削ってもいいかもしれないが・・・

[TinyLance-v0.9](https://github.com/horie-t/lance-rocket/tree/TinyLance-v0.9)でタグ付け。

### 1stステップ

#### 開発環境の構築

##### リポジトリのクローン。Lance Rocket SDKは不要で、Lance Rocketのリポジトリだけで十分。bootromを開発していくので。

```
git clone --recursive -b TinyLance-v0.9 https://github.com/horie-t/lance-rocket.git
```

##### 開発ツールのインストール。

```
cd lance-rocket/rocket-chip
export RISCV=/usr/local/share/riscv    # 好みのディレクトリに変更可能
export MAKEFLAGS="$MAKEFLAGS -j4"      # 4は開発PCのCPUのコア数の2倍ぐらいでOK
./build.sh
./build-rv32ima.sh
```

#### 移植に必要なTinyLanceの仕様

TinyLance(元になったFreedom E300)のリセット時のプログラム・カウンタの値(リセット・ベクタ)、メモリ・マップ、UARTのレジスタに関する知識が必要。

##### リセット・ベクタ

リセットにプログラム・カウンタは `0x10000` にセットされる。

この値は、[System.scala](https://github.com/horie-t/lance-rocket/blob/TinyLance-v0.9/src/main/scala/lancerocket/tinylance/System.scala) で、

```scala
class TinyLanceSystemModuleImp[+L <: TinyLanceSystem](_outer: L)
(中略)
  // Reset vector is set to the location of the mask rom
  val maskROMParams = p(PeripheryMaskROMKey)
  global_reset_vector := maskROMParams(0).address.U
```

と、設定される。マスクROMの設定値は、[Config.scala](https://github.com/horie-t/lance-rocket/blob/TinyLance-v0.9/src/main/scala/lancerocket/tinylance/Config.scala)で、以下のようアドレスが設定されている。

```scala
class TinyLancePeripherals extends Config((site, here, up) => {
(中略)
  case PeripheryMaskROMKey => List(
    MaskROMParams(address = 0x10000, name = "BootROM"))
```

##### メモリ・マップ

メモリ・マップは、Configファイルを見れば、だいたい分かる。

```
class TinyLancePeripherals extends Config((site, here, up) => {
  case PeripheryGPIOKey => List(
    GPIOParams(address = 0x10012000, width = 32, includeIOF = true))
  case PeripheryUARTKey => List(
    UARTParams(address = 0x10013000))
  case PeripherySeg7LEDKey => List(
    Seg7LEDParams(address = 0x10017000))
  case PeripheryMockAONKey =>
    MockAONParams(address = 0x10000000)
  case PeripheryMaskROMKey => List(
    MaskROMParams(address = 0x10000, name = "BootROM"))
})
```

makeでverilogをターゲットに実行した時に、出力される結果が確実。上記Configファイル以外で設定されている値も出力される。

```
Generated Address Map
	       0 -     1000 ARWX  debug-controller@0             # デバッグモジュール
	   10000 -    12000  R XC rom@10000                      # Boot ROM(ステップ1ではここを書き換える)
	 2000000 -  2010000 ARW   clint@2000000                  # 内部割り込み等の制御用
	 c000000 - 10000000 ARW   interrupt-controller@c000000   # 外部割り込み
	10000000 - 10001000 ARW   aon@10000000                   # Always ON モジュール(タイマーモジュール等)
	10012000 - 10013000 ARW   gpio@10012000                  # GPIO(LED等とつなぐ、UARTもここを経由)
	10013000 - 10014000 ARW   serial@10013000                # UART
	10017000 - 10018000 ARW   seg7led@10017000               # 7セグメントLED
	80000000 - 80004000 ARWX  dtim@80000000                  # Data Tightly Integraged Memory(CPUの直結のRAM。いわゆる、スクラッチパッド・メモリ)
```

RAMは、80000000 - 80004000 の範囲なので、spレジスタは、80004000に設定すればよい。

UARTのレジスタ・マッピングは、serial@10013000 から開始して、『Freedom E300 Platform Reference Manual』(https://www.sifive.com/documentation/freedom-soc/freedom-e300-platform-reference-manual/) の「Chapter 12Universal AsynchronousReceiver/Transmitter (UART)」 のレジスタを参照すればよい。

ただし、UARTの出力は、GPIOを経由しているので、以下のように設定が必要。

```c
    *(int32_t *)(GPIO_CTRL_ADDR + GPIO_IOF_SEL) &= ~IOF0_UART0_MASK;
    *(int32_t *)(GPIO_CTRL_ADDR + GPIO_IOF_EN) |= IOF0_UART0_MASK;
```

移植結果は、[KOZOS-1st-step](https://github.com/horie-t/lance-rocket/blob/KOZOS-1st-step/src/main/c_cpp/bootrom/kozos/serial.c)の通り。


### 4thステップ

Kermitの設定。Ubuntuの場合、以下の作業が必要

```
set protocol xmodem rx {rx -a} {sx %s} {sx -a %s} rx rx
```

sendコマンドオプション。BINARYオプションをつけないとText(DOS File)で送信される?
```
SEND /BINARY defines.h
```