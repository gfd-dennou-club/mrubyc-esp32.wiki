# mruby/c 環境構築 (Windows 11)

## [必要なら] Ruby のインストール

PowerShell から Ruby が実行できるか確認しておく．PowerShell から ruby -v を実行してバージョンが表示されれば OK．

```
> ruby -v
```

もし Ruby がインストールされていない場合は，Ruby をインストールする．[[Ruby 公式|https://www.ruby-lang.org/ja/documentation/installation/]] よりダウンロードしてインストールするか，PowerShell を管理者で実行し winget コマンドでインストールする．

```
> winget install ruby
```

## mruby のインストール

Windows 用のバイナリを用意する．公式では Windows 用バイナリが配布されていないので以下に置くが，利用は自己責任で．

[mrbc.zip (mruby 3.4.0)](https://github.com/user-attachments/files/26396439/mrbc.zip)


### [参考] mruby のクロスコンパイル

以下は自分で Windows 用バイナリを作るときの手順である．WSL2 上でコンパイルするために，mruby を git clone する．

```
$ sudo apt update
$ sudo apt install build-essential git ruby mingw-w64
$ git clone https://github.com/mruby/mruby.git
$ cd mruby
```

クロスコンパイルをする．

```
$ MRUBY_CONFIG=build_config/cross-mingw.rb ruby minirake
```

ビルドされたファイルを確認する．

```
$ ls build/cross-mingw/bin/

  mirb.exe  mrbc.exe  mrdb.exe  mruby.exe  mruby-strip.exe
```

mrbc.exe を適当なフォルダ (今回は C:\bin) にコピーする．

```
$ cp mrbc.exe /mnt/c/bin/
```


## mkspiffs 

公式が Windows 用バイナリを配布しているので，
https://github.com/igrr/mkspiffs/releases から，mkspiffs-0.2.X-esp-idf-win32.zip をダウンロードして展開する．

展開したファイル内の mkspiffs.exe を適当なフォルダ (今回は C:\bin) にコピーする．

<img width="700" alt="image" src="https://github.com/user-attachments/assets/c8c79153-8e7f-424e-b67d-273ad404a411" />

## GNU make のインストール

make コマンドが必要なのでインストールしておく

```
> winget install GnuWin32.Make
```

## パスを設定

1. スタートメニューを右クリック
2. 「システム」 → 「システムの詳細設定」
3. 「環境変数(N)…」をクリック
4. 上半分の 「ユーザー環境変数」 で Path を選択 → 「編集」
5.「新規」 → C:\bin と C:\Program Files (x86)\GnuWin32 を入力

<img width="511" height="161" alt="image" src="https://github.com/user-attachments/assets/86c32406-1f6d-42d2-a615-1435733d96e7" />


## mruby/c for ESP32 の動作テスト

```
> cd C:\esp\v5.5.4\
> git clone https://github.com/gfd-dennou-club/mrubyc-esp32.git
> cd .\mrubyc-esp32\
> make flash
> make spiffs 
> make monitor
```