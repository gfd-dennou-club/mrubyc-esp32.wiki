## 1. esptool.py のインストール

VM の書き込みで使う epstool.py をインストールする．
```
$ sudo pip install esptool 
```

## 2. デバイス名の確認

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

## 3. マイコンへのファームウェアの書き込み

本リポジトリを git clone し，その後に firmware ディレクトリ以下に含まれている *.bin ファイルをマイコンへ書き込む．

```
$ git clone https://github.com/gfd-dennou-club/mrubyc-esp32.git
$ cd mrubyc-esp32
$ make flash-vm
```
