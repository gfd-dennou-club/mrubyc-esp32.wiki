# はじめに

本ドキュメントでは Linux (Debian) 環境における開発者向け環境構築方法を述べる．

# 依存するソフトウェアのインストール

## ESP-IDF 環境の構築

ESP32 マイコンの標準開発環境である ESP-IDF をインストールする．ESP-IDF のバージョンは 4.2 系 (2022/04/15 現在の最新は v4.2.3) にすること．

公式ドキュメント: https://docs.espressif.com/projects/esp-idf/en/latest/get-started/linux-setup.html

```
$ sudo apt-get install git wget flex bison gperf python3 python3-pip python3-setuptools python3-serial python3-click python3-cryptography python3-future python3-pyparsing python3-pyelftools python3-libusb1 cmake ninja-build ccache
$ sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10

$ mkdir ~/esp
$ cd ~/esp
$ git clone --recursive -b v4.2.3 https://github.com/espressif/esp-idf.git
$ cd esp-idf
$ ./install.sh

$ . ./export.sh 
```

ESP-IDF を使う前にいちいち export.sh を実行するのは面倒なので, ~/.bashrc に追加しておくとよいだろう.
```
$ echo ". $HOME/esp/esp-idf/export.sh" >> ~/.bashrc
```

Debian 系の場合は，ユーザを dialout グループに入れておかないとセンサに書き込みができない．

```
# usermod -a -G dialout <自分のユーザ名>
```

## Ruby, mruby/c 環境の構築

Ruby は Debian パッケージを利用する．

```
# apt update
# apt install ruby
```

mruby は ver. 2.1.0 をインストールする．本 mrubyc-esp32 リポジトリが mruby-2.1.0 に依存しているからである．
  
```
$ git clone -b 2.1.0 https://github.com/mruby/mruby.git
$ cd mruby
$ ./minirake
$ sudo cp bin/* /usr/local/bin/
```

## mkspiffs のビルド

rubyのバイナリデータをSPIFFS用のイメージにする「[mkspiffs](https://github.com/igrr/mkspiffs)」をインストールする．

```shell
$ git clone --recursive https://github.com/igrr/mkspiffs
$ cd mkspiffs
$ ./build_all_configs.sh --esp-idf
```

mkspiffs の確認. SPIFFS_OBJ_META_LEN の数字が 4 であることを確認すること．
```shell
$ ./mkspiffs --version
mkspiffs ver. 0.2.3-7-gf248296
Build configuration name: esp-idf
SPIFFS ver. 0.3.7-5-gf5e26c4
Extra build flags: -DSPIFFS_OBJ_META_LEN=4
SPIFFS configuration:
  SPIFFS_OBJ_NAME_LEN: 32
  SPIFFS_OBJ_META_LEN: 4.  # ここが「4」になっていること
  SPIFFS_USE_MAGIC: 1
  SPIFFS_USE_MAGIC_LENGTH: 1
  SPIFFS_ALIGNED_OBJECT_INDEX_TABLES: 0
$ sudo cp ./mkspiffs /usr/local/bin/
```

# 動作確認

動作確認前に，ESP32 のデバイス名を調べることが必要です．
Linux では，/dev/ttyUSB0 といった名前となるのが通例です．


## VM のコンパイルと書き込み

リポジトリをクローンする．

```shell
$ git clone https://github.com/gfd-dennou-club/mrubyc-esp32.git 
$ cd mrubyc-esp32
```

開発者モードへ変更. これは単に Makefile.dev を Makefile にリンクしているだけである．

```shell
$ make dev-mode
```

make menuconfig で "Serial flasher config" と "mrubyc-esp32 Configuration" の項目を確認してから，make, make flash する．

+ "Serial flasher config" において，ESP32 マイコンのデバイス名を指定する．
+ "mrubyc-esp32 Configuration" において，ESP32 マイコンのどの機能を有効にするか選択する (動作確認の時は特に変更する必要はない)．

```
$ make menuconfig
$ make
$ make flash         
```
## メインプログラム (master.rb) のコンパイルと書き込み

master.rb をコンパイル・実行してみる．"Hello World" を定期的に表示するだけのプログラムとなっている．

```shell
$ cat mrblib/master.rb

  while true  
    puts "Hello World!"  
    sleep 5  
  end  
```

make spiffs で書き込み，make monitor でモニタ出力，を行うことができる．
モニタ出力を止めるときは Ctrl-] を打鍵する．
```shell
$ make spiffs monitor
```
なお，Flashの領域は partition.csv で管理されており、ESP32 の SPIFFS で設定できる最小サイズである 16KB(0x4000) に設定してある．

## 補足

mkspiffs を利用せず，従来のファームウェアに戻すには，make menuconfig で "USE ESP32 Firmware Flash" にチェックを入れる

```shell
$ cd iotex-esp32-mrubyc
$ make menuconfig
    mrubyc-esp32 Configuration  --->
          [*] USE ESP32 Firmware Flash # チェックを入れて、Ctrl+Sで保存
$ make 
$ make flash
```
