# Lance Rocket wikiへようこそ!

## KOZOS on RISC-V

[kozos](https://github.com/horie-t/lance-rocket/tree/kozos) ブランチにて、KOZOSをTiny Lanceに移植中です。

以下、移植作業メモ

### 4thステップ目

Kermitの設定。Ubuntuの場合、以下の作業が必要

```
set protocol xmodem rx {rx -a} {sx %s} {sx -a %s} rx rx
```

sendコマンドオプション。BINARYオプションをつけないとText(DOS File)で送信される?
```
SEND /BINARY defines.h
```