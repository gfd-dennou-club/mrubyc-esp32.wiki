# はじめに

また，本ドキュメントは OS として Linux (Debian) や Raspberry Pi を用いることを想定する．
以下では初めの 1 歩として Hello World を表示させるための手順を示す．

## 準備

プログラムの作成と書き込みを行うためには，事前に「[[環境設定|Users_環境構築]]」を行う必要がある．と「[[VM書き込み|Users_VM書き込み]]」をする必要がある．

## Ruby コードの作成

mrblib/master.rb にコード書く．

```
$ vi mrblib/master.rb

   ....
```

## 作成した ruby コードのコンパイルと書き込み

master.rb を書き換えるたびに以下を実行する．

```
$ make spiffs
```

## モニタ出力の確認 

### screen コマンドを利用する場合 

screen コマンドで確認する．/dev/ttyUSB0 は ESP32 マイコンのデバイス名であり，環境によっては異なる名前となる場合もあるので注意すること．通信速度 (baud rate) は 115200 で固定である．

screen コマンドを終了させる時は，Ctrl-a k (コントロールキーと a キーを一緒に押した後，k キーを押す) である．
また，ログを最初から見るときは BOOT ボタンを押すと良い．


```
$ screen /dev/ttyUSB0 115200
```

### ESP-IDF の idf_monitor.py コマンドを利用する場合

ESP-IDF 環境がインストール済の場合には，make monitor (idf_monitor.py コマンドの実行) でモニタ出力を確認することができる．

以下の例の <ESP-IDF DIR> の部分は，自分の環境の ESP-IDF をインストールしたディレクトリに合わせて欲しい

```shell
$ source <ESP-IDF DIR>/export.sh
$ make monitor
```