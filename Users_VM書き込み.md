# はじめに

プログラムを書き込むためには，事前に「[[環境設定|Users_環境構築]]」をする必要がある．
本ドキュメントは OS として Linux (Debian) や Raspberry Pi を用いることを想定している．

## VM の取得

本リポジトリを git clone すればよい．firmware 以下に VM が含まれている．

```
$ git clone https://github.com/gfd-dennou-club/mrubyc-esp32.git
```

## VM の書き込み

このコマンドで本リポジトリの firmware ディレクトリ以下に置かれている *.bin ファイルがマイコンへ書き込まれる．
ESP32 マイコンに対して最初に 1 回実行すればよい．

### シングルタスク版 VM の書き込み

```
$ make flash-vm
```

### マルチタスク版 VM の書き込み

```
$ make flash-vm-multi
```