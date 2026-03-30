# ESP-IDF のセットアップ (Windows11 using ESP-IDF Installation Manager (EIM))

[[Espresiff のマニュアル|https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/windows-setup.html]] を参考にして Windows11 に ESP-IDF 環境をインストールする．

## 準備

Git と Python をインストールしておく必要がある．
既にこれらがインストールされている場合は特に何もする必要がないが，
インストールされていない場合にはインストールする．

例えば以下のように，Windows PowerShell を管理者権限で実行し， winget コマンドでインストールすることができる．

```
> winget.exe install Git.Git 
> winget.exe install Python
```

## EIM (ESP-IDF Installation Manager) のインストール

EIM には GUI 版と CLI 版があるが，今回は GUI でのインストールは諦め，CLI 版を使うことにした．
何度か試したが，GUI 版では Submodules のインストール段階でダウンロードがなかなか進まなく時間ばかりがかかった．

Windows PowerShell を管理者権限で実行し，Winget コマンドで CLI 版をインストールする．

```
> winget install Espressif.EIM-CLI
```

## CLI 版でのセットアップ

インストール前に Windows PowerShell を再起動する必要がある．
今回は 2026/03/30 現在，mrubyc-esp32 でサポートしている v5.5.4 をインストールする．-i オプションでバージョンを指定する．

```
> eim install -i v5.5.1
```

## 動作確認 (デバイスマネージャー)

PC にマイコンを接続する．デバイスマネージャーを起動し，「ポート (COM と LPT)」を確認する．「USB Serial Port (COM ...)」が存在するかを確認する．

<img width="764" height="550" alt="image" src="https://github.com/user-attachments/assets/b987fca2-a616-4bd9-b7e1-f68fce715972" />


## 動作確認

デスクトップ上にアイコンが作成されるので，それをクリックする

<img width="115" height="69" alt="image" src="https://github.com/user-attachments/assets/d7fdbfbf-2eee-4887-a3e7-b9f2ec7279d9" />

ESP-IDF の L チカのサンプルを取得し，それを動かしてみる．

まずはデスクトップ上に専用のフォルダを作成し，そこへ移動する．

```
> mkdir esp-5.5.4
> cd .\esp-5.5.4\
```

次に，サンプルを取得して，そのフォルダに移動する．

```
> cp -r 'C:\esp\v5.5.4\esp-idf\examples\get-started\blink\' ./
> idf.py menuconfig
> cd .\blink\
```

menuconfig を実行し，マイコン上の LED のピン番号を指定する．

```
> idf.py menuconfig

   Example Configuration > (13) Blink GPIO number  [ピン番号を 13 (マイコンボード上の LED のピン番号) に変更]
```

ビルド (build) して，マイコンに書き込み (flash)，実行・シリアルモニタの表示 (monitor) を行う．

```
> idf.py build
> idf.py flash
> idf.py monitor
```

