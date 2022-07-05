# はじめに

また，本ドキュメントは OS として Linux (Debian) や Raspberry Pi を用いることを想定する．
以下では初めの 1 歩として Hello World を表示させるための手順を示す．

## 準備

プログラムの作成と書き込みを行うため，事前に以下を行っておくこと．

+ [[実行環境設定|Users_環境構築]]


## ライブラリの取得と VM の書き込み

本リポジトリを git clone し，その後に firmware ディレクトリ以下に含まれている VM (*.bin) ファイルをマイコンへ書き込む．
VM の書き込みは ESP32 マイコンに対して最初に 1 回実行すればよい． 

```
$ git clone https://github.com/gfd-dennou-club/mrubyc-esp32.git
$ make flash-vm
```

### ESP32 マイコンのデバイス名の確認

ESP32 マイコンは /dev/tty* というデバイス名で認識されていることが普通である. 
/dev/tty* を調べ, "USB" と付くもの，もしくは，tty.<USB-Serial の型番> を探す. Linux の場合は /dev/ttyUSB0 となるのが普通である.

```
$ ls /dev/tty*

  ...(略)...
```

もし，デバイス名が /dev/ttyUSB0 以外だった場合には，環境変数 ESP32PORT を設定すること (もしくは，Makefile の "port0 = " の行を適切に修正すること)．

```
$ export ESP32PORT=/dev/ttyUSB1
```

## mrubyc-esp32 リポジトリへの移動

VM の書き込みのために，すでに mrubyc-esp32 リポジトリを git clone しているはずなので，そこに移動する．

```
$ cd mrubyc-esp32
```

## Ruby コードの作成

src/master.rb にコード書く．とりあえず，定期的に Hello World を表示するプログラムを書いてみると良い．

```
$ vi src/master.rb

     while true
       puts "Hello World!"
       sleep 5
     end
```

## 作成した ruby コードのコンパイルと書き込み

master.rb を書き換えるたびに以下を実行する．

```
$ make spiffs

    Toolchain path: /home/user/.espressif/tools/xtensa-esp32-elf/esp-2020r3-8.4.0/xtensa-esp32-elf/bin/xtensa-esp32-elf-gcc
    Toolchain version: esp-2020r3
    Compiler version: 8.4.0
    .... 以下略 ....
```

## モニタ出力の確認 

```
$ make monitor-vm

  ...(中略)...

  Hello World!
  Hello World!
  Hello World!

  ...(以下略)...
```
