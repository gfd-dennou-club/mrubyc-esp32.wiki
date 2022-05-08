# はじめに

本ドキュメントでは Linux (Debian) 環境における mrubyc-esp32 リポジトリの使い方を述べる．

# 使い方の基本

後述の「環境設定」を行ったのち，以下のコマンド群で利用する．

## VM の書き込み

このコマンドで本リポジトリの firmware ディレクトリ以下に置かれている *.bin ファイルがマイコンへ書き込まれる．

```
$ make flah
```

## 作成した ruby コードのコンパイルと書き込み

```
$ make spiffs
```

## モニタ出力の確認

```
$ screen /dev/ttyUSB0 115200
```


# 環境構築

## Debian パッケージのインストール

```
# apt update
# apt install ruby screen
```

## USB デバイスのアクセス権限の設定

Debian 系の場合は，ユーザを dialout グループに入れておかないとセンサに書き込みができない．

```
# usermod -a -G dialout <自分のユーザ名>
```

## esptool.py のインストール

VM の書き込みで使う epstool.py をインストール．

$ sudo pip install esptool 

## mruby/c 環境の構築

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
