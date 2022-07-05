## はじめに

マイコンで mruby/c を使う場合，マイコンの開発環境に mruby/c 関連のソースを加えて，VM をコンパイルすることになる．
本リポジトリでは，ESP32 マイコンの公式開発環境 (ESP-IDF 環境, C 言語) のソースツリーに mruby/c 関連のソースコードを
加え，C 言語と mruby/c コードを一緒にコンパイルしている．この時，メインプログラムはあくまで C 言語側である．
なお，Ruby では RubyGems, mruby では mrbgems としてそれぞれライブラリ管理の仕組みが存在するが，
mruby/c では同等な拡張ポイントはない．

本リポジトリのディレクトリ構造は，ESP-IDF の標準形に準拠している．
main 以下に C 言語のファイル，components 以下にユーザの拡張ライブラリを置くことになっているため，
mruby/c の VM を make するためのソースコードは components 以下に置いている．
また，本リポジトリ独自の mruby/c ソースを置くためのディレクトリとして mrblib を用意している．

```
   $ tree -L 4 iotex-mrubyc-esp32/

     mrubyc-template-esp32/
     ├── Makefile
     ├── bin                    実行ファイル
     ├── components             外部リポジトリから取り込んだソースの置き場
     │   └── mrubyc              mruby/c の VM のソースなど
   ..........(中略)...............
     ├── main                   C 言語のソース置き場
     │   ├── component.mk
     │   └ mrbc_esp32_gpio.c    
     │   └ mrbc_esp32_gpio.h
   ..........(中略)...............
     │   └── main.c            メインプログラム (C 言語側)
     └── mrblib                リポジトリ独自の Ruby ソース置き場 (クラス定義)  
     │   ├── adc.rb
     │   ├── gpio.rb
   ..........(中略)...............
     └── src                   メインプログラム (Ruby 側)
         ├── master.rb
         └── slave.rb

```

## プログラム作成・VMコンパイル・書き込みのやり方

### 準備

リポジトリをクローンする．

```shell
$ git clone https://github.com/gfd-dennou-club/mrubyc-esp32.git 
$ cd mrubyc-esp32
```

ESP-IDF の環境変数を export する．上記の通りにインストールしていれば ~/esp/esp-idf/export.sh に
環境変数設定用のスクリプトが存在する．別のディレクトリに esp-idf をインストールした場合には，
~/esp/esp-idf の部分を適切に書き換えて欲しい．

```shell
$ source ~/esp/esp-idf/export.sh
```

### プログラムの作成

メインプログラムは master.rb に設置する．
以下は "Hello World" を定期的に表示するだけのプログラムとなっている．

```shell
$ cat mrblib/master.rb

  while true  
    puts "Hello World!"  
    sleep 5  
  end  
```

自作クラスの作成や，外部リポジトリで定義されたクラスを取り込む場合は，
[[自作クラスの追加|Developers_自作クラスの追加]]，[[外部のデバイス用クラスの取り込み|Developers_外部のデバイス用クラスの取り込み]] を参照されたい．


### VM のコンパイル

VM に組み込む機能を選択する．
make menuconfig で "Serial flasher config" と "mrubyc-esp32 Configuration" の項目を確認してから，make, make flash する．

```shell
$ make menuconfig

   "Serial flasher config" において，ESP32 マイコンのデバイス名を指定する．
   "mrubyc-esp32 Configuration" において，ESP32 マイコンのどの機能を有効にするか選択する (動作確認の時は特に変更する必要はない)．
```

コンパイルする．make コマンドで実行できる．

```shell
$ make 
```

### マイコンへの書き込み

マイコンの書き込み

```shell
$ make flash         
```

make spiffs で master.rb をコンパイルしてマイコンに書き込む．
さらに，make monitor でモニタ出力，を行うことができる．
モニタ出力を止めるときは Ctrl-] を打鍵する．spiffs と monitor は同時に make の引数として与えることができる．

```shell
$ make spiffs monitor
```
