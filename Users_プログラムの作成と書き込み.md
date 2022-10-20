## 1. はじめに

また，本ドキュメントは OS として Linux (Debian) や Raspberry Pi を用いることを想定する．
以下では初めの 1 歩として Hello World を表示させるための手順を示す．



## 2. 必要なソフトウェアのインストール

プログラムの作成と書き込みを行うため，事前に以下を行っておくこと．

+ [[実行環境設定|Users_環境構築]]

## 3. 準備

### ESP32 マイコンのデバイス名の確認

ESP32 マイコンは /dev/tty* というデバイス名で認識されていることが普通である. 
/dev/tty* を調べ, "USB" と付くもの，もしくは，tty.<USB-Serial の型番> を探す. Linux の場合は /dev/ttyUSB0 となるのが普通である.

```
$ ls /dev/tty*

  ...(略)...
```

もし，デバイス名が /dev/ttyUSB0 以外だった場合には，環境変数 ESP32PORT を設定すること (もしくは，Makefile の "port0 = " の行を適切に修正すること)．

```
$ export PORT=/dev/ttyUSB1
```

### ライブラリの取得と VM の書き込み

本リポジトリを git clone し，その後に firmware ディレクトリ以下に含まれている VM (*.bin) ファイルをマイコンへ書き込む．
VM の書き込みは ESP32 マイコンに対して最初に 1 回実行すればよい． 

```
$ git clone https://github.com/gfd-dennou-club/mrubyc-esp32.git
$ cd mrubyc-esp32
$ make flash-vm
```

## 4. プログラムの作成と実行 [シングルタスク]

mrubyc-esp32 ディレクトリ内でプログラムの作成・マイコンへの書き込み・モニタ出力を実行する．

### Ruby コードの作成

src/master.rb にコード書く．まずは定期的に Hello World を表示するプログラムを書いてみると良い．

```
$ vi src/master.rb

     while true
       puts "Hello World!"
       sleep 5
     end
```

### 作成した ruby コードのコンパイルとマイコンへの書き込み

master.rb を書き換えるたびにコンパイルとマイコンへの書き込みを実行する．これは make spiffs というコマンドでまとめて行うことができる．

```
$ make spiffs

    Toolchain path: /home/user/.espressif/tools/xtensa-esp32-elf/esp-2020r3-8.4.0/xtensa-esp32-elf/bin/xtensa-esp32-elf-gcc
    Toolchain version: esp-2020r3
    Compiler version: 8.4.0
    .... 以下略 ....
```

### モニタ出力の確認 

モニタ出力の確認は make vm-monitor コマンドで行うことができる．モニタを終了する場合は Ctrl-] を打鍵すること (コントロールキーと ] キーを同時に押すこと)．
なお，上記のコンパイルとマイコンへの書き込みと同時にモニタ出力を行いたい場合には，make spiffs vm-monitor とつなげて実行することができる．

```
$ make spiffs-monitor

  ...(中略)...

  Hello World!
  Hello World!
  Hello World!

  ...(以下略)...
```

## 5. プログラムの作成と実行 [マルチタスク]

mrubyc-esp32 リポジトリで配布している VM はマルチタスクに対応している．マルチタスクで動かす場合には，
src ディレクトリ以下の master.rb と slave.rb の 2 つに，並行して動作させるプログラムを書きこめばよい．
なお，シングルタスクでの動作に戻す場合は，src/slave.rb ファイルの中身を全てコメントアウトすれば良い．

### Ruby コードの作成

src/master.rb にコード書く．マスターとスレーブで異なる周期で Hello World を表示するだけでなく，
スレーブで設定した変数をマスターで表示するようにしてみる．なお，
共有変数を使う場合は変数名の先頭に $ (ドル) 記号を付すこと．

```
$ vi src/master.rb

     $msg = "ESP32"
     while true 
       puts "hello world from #{$msg} (master)"
       sleep 1   # 1 秒おき
     end

$ vi src/slave.rb

     i = 1
     while true
       puts "hello world from ESP32 (slave) #{i}"

       if ( i % 2 == 0 )
         $msg = "hoge"
       else
         $msg = "peke"
       end
       i += 1
       sleep 5   # 5 秒おき
     end
```

### 作成した ruby コードのコンパイルとマイコンへの書き込み

master.rb を書き換えるたびにコンパイルとマイコンへの書き込みを実行する．これは make spiffs というコマンドでまとめて行うことができる．

```
$ make spiffs

    Toolchain path: /home/user/.espressif/tools/xtensa-esp32-elf/esp-2020r3-8.4.0/xtensa-esp32-elf/bin/xtensa-esp32-elf-gcc
    Toolchain version: esp-2020r3
    Compiler version: 8.4.0
    .... 以下略 ....
```

### モニタ出力の確認 

モニタ出力の確認は make vm-monitor コマンドで行うことができる．モニタを終了する場合は Ctrl-] を打鍵すること (コントロールキーと ] キーを同時に押すこと)．
以下の例は，コンパイル・マイコンへの書き込み・モニタ出力を同時に行うものとなっている．

```
$ make spiffs spiffs-monitor

  Toolchain path: /home/user/.espressif/tools/xtensa-esp32-elf/esp-2020r3-8.4.0/xtensa-esp32-elf/bin/xtensa-esp32-elf-gcc
  Toolchain version: esp-2020r3
  Compiler version: 8.4.0

  ...(中略)...

   hello world from ESP32 (master)
   hello world from ESP32 (slave) 1
   hello world from peke (master)
   hello world from peke (master)
   hello world from peke (master)
   hello world from peke (master)
   hello world from ESP32 (slave) 2
   hello world from hoge (master)
   hello world from hoge (master)
   hello world from hoge (master)
   hello world from hoge (master)
   hello world from hoge (master)
   hello world from ESP32 (slave) 3
   hello world from peke (master) 
   hello world from peke (master)
   hello world from peke (master)
   hello world from peke (master)
   hello world from peke (master)
   hello world from ESP32 (slave) 4
   hello world from hoge (master)
   hello world from hoge (master)

  ...(以下略)...
```
