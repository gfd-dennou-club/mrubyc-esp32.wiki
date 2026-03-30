# mruby/c 環境構築 (Windows 11)

以下では，mruby のインストールに rbenv を用いる．
もし Ruby がインストールされていない場合は，rbenv を使ってインストールすることもできる．

## Ruby のインストール

もし Ruby がインストールされていない場合は，mruby のインストール前に Ruby をインストールしておく．

インストールしていない場合は，[[Ruby 公式|https://www.ruby-lang.org/ja/documentation/installation/]] よりダウンロードしてインストールすれば良い．

もしくは，PowerShell を管理者で実行し winget コマンドでインストールすることもできる．

```
> winget install ruby
```

## mruby のインストール

Windows 用のバイナリが公開されていないようなので，自分でコンパイルする．


### mruby のクロスコンパイル

WSL2 上でコンパイルするために，mruby を git clone する．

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
mrbc.exe を C:\bin にコピーする．


## mkspiffs 

https://github.com/igrr/mkspiffs/releases から，mkspiffs-0.2.X-esp-idf-win32.zip をダウンロードして展開する．

展開したファイル内の mkspiffs.exe を C:\bin にコピーする．

<img width="700" alt="image" src="https://github.com/user-attachments/assets/c8c79153-8e7f-424e-b67d-273ad404a411" />

## パスを設定

1. スタートメニューを右クリック
2. 「システム」 → 「システムの詳細設定」
3. 「環境変数(N)…」をクリック
4. 上半分の 「ユーザー環境変数」 で Path を選択 → 「編集」
5.「新規」 → C:\bin を入力

<img width="511" height="161" alt="image" src="https://github.com/user-attachments/assets/86c32406-1f6d-42d2-a615-1435733d96e7" />

## テスト

まずは make をインストールする．ちょっと古いようだが，

```
> winget install GnuWin32.Make
```

```
> cd C:\esp\v5.5.4\
> git clone https://github.com/gfd-dennou-club/mrubyc-esp32.git
> cd .\mrubyc-esp32\
> make
```