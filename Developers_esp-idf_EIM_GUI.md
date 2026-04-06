# ESP-IDF のセットアップ (Windows11 with ESP-IDF Installation Manager (EIM-GUI))

[[Espresiff のマニュアル|https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/windows-setup.html]] を参考にして Windows11 に ESP-IDF 環境をインストールする．およそ 10 GB のディスク容量を消費する．

インストール中に，残り時間が「数時間」と出ることがあるが，たいていの場合は 30 分程度でインストールが完了する．
「数時間」と表示されても慌てず騒がず待って欲しい．

## 準備

VS code，Git，Python がインストールされているか確認する．もしインストールされていないときは，ESP-IDF をインストールする前に 
VS code，git, python をインストールすること．

インストールされているか確認するためには，PowerShell を立ち上げ，以下のようにコマンドを実行してみる．
Python や git のバージョンが表示されれば OK である．

<img width="600" alt="image" src="https://github.com/user-attachments/assets/02570259-7545-4b4d-9ba6-891669c7a61a" />

```
> python --version
Python 3.13.12

> git -v
git version 2.53.0.windows.2

> code -v
1.113.0
cfbea10c5ffb233ea9177d34726e6056e89913dc
x64
``` 

もしインストールされていなければ，VS Code, Python, Git のホームページから
インストーラーをダウンロードして実行しても良いが，PowerShell 上で
winget コマンドでインストールするのが簡単である．
その場合は，Windows PowerShell を「管理者権限」で起動し (アイコンを右クリックすると「管理者として実行」が表示される)， 
以下のように winget コマンドでインストールする．

```
> winget.exe install Git.Git 
> winget.exe install Python
> winget.exe install vscode
```

vscode, git, python をインストールしたら，右上のバツ印をクリックして PowerShell を閉じること．

## EIM (ESP-IDF Installation Manager) のインストール

EIM には GUI 版と CLI 版があるが，このドキュメントでは GUI 版を利用する．

### インストール方法 1:

ダウンロードサイト (https://dl.espressif.com/dl/eim/) から，
インストーラー eim-gui-windows-x64.exe をダウンロードして実行する．

### インストール方法 2: 

Windows PowerShell を「管理者権限」で起動し (アイコンを右クリックすると「管理者として実行」が表示される)， 
Winget コマンドで GUI 版をインストールする．

```
> winget install Espressif.EIM
```

EIM をインストールしたら，右上のバツ印をクリックして PowerShell を閉じること．

## EIM (GUI) 版でのセットアップ

今回は 2026/03/30 現在，mrubyc-esp32 でサポートしている v5.5.4 をインストールする．

EIM を起動し，「Start Installation」をクリック

<img width="600" alt="スクリーンショット 2026-03-30 175215" src="https://github.com/user-attachments/assets/0b4c8fa2-1646-4230-a361-b6a9d1209a7a" />

「Install ESP-IDF」は「Custom Installation」をクリック

<img width="600" alt="スクリーンショット 2026-03-30 175915" src="https://github.com/user-attachments/assets/aa36677d-8e95-4de2-9a05-e6212498a755" />

「Prerequest Check」，「Python Sanity Check」は問題なければ表示されないことがある．前述のように git, python を事前にインストールしておけば問題は生じないはずである．

「Select Target Chips」は「esp32」を選択

<img width="600" alt="スクリーンショット 2026-03-30 182510" src="https://github.com/user-attachments/assets/40daf3e7-7c9b-42bc-b38e-78a797ab0e94" />

「Select ESP-IDF Versions」は「v5.5.4」をクリック

<img width="600" alt="スクリーンショット 2026-03-30 182604" src="https://github.com/user-attachments/assets/6ad0724e-0dba-4a02-b2ce-afb406fc4ad0" />

「Select Download Mirrors」はデフォルトのままで良い

<img width="600" alt="スクリーンショット 2026-03-30 182659" src="https://github.com/user-attachments/assets/7e7301a0-6bc0-4fd9-a689-944f7e087c9f" />

「Select ESP-IDF Features」はデフォルトのまま (core のみ) で良い

<img width="600" alt="スクリーンショット 2026-03-30 182759" src="https://github.com/user-attachments/assets/f8dc9dab-ddee-4b90-b9df-15a8a6406733" />

「Select Tools」もデフォルトのまま．

<img width="600" alt="スクリーンショット 2026-03-30 182841" src="https://github.com/user-attachments/assets/e2525b59-51d8-4541-9e05-38f86360fa53" />

「Select Installation Path」では「 C:\esp\ 」(デフォルト) を選択

<img width="600" alt="image" src="https://github.com/user-attachments/assets/c2790576-287e-4178-ab25-4ab89b5fd149" />


「Installlation Progress」では，インストールする ESP-IDF のバージョンを確認し，「Start Installation」をクリック

<img width="600" alt="スクリーンショット 2026-03-30 183017" src="https://github.com/user-attachments/assets/73278cf1-1f59-4dbc-820f-f812914febf8" />

SUｂmodules のインストールのところでプログレスバーが止まり (下図では 15% のまましばらく停止していた) ，
インストール完了までの残り時間が「数時間」となることがあるが，しばらく放置しておけばよい．
たいていの場合は 10～30 分も待てばインストールが進む．

<img width="600" alt="スクリーンショット 2026-03-30 183100" src="https://github.com/user-attachments/assets/c99d6568-c673-4fd7-a252-ea46525614f7" />

インストールが終わると「Complete Installation」が表示されるので，それをクリックする．

<img width="600" alt="スクリーンショット 2026-03-30 185717" src="https://github.com/user-attachments/assets/23e5dd9a-1263-406d-9974-369e7a06cad2" />


## 動作確認 (デバイスマネージャー)

PC にマイコンを接続する．デバイスマネージャーを起動し，「ポート (COM と LPT)」を確認する．「USB Serial Port (COM ...)」が存在するかを確認する．

<img width="560" alt="image" src="https://github.com/user-attachments/assets/a65d7957-5a87-4e2a-a5ec-08a94b98350b" />

## 動作確認

デスクトップ上にアイコンが作成されるので，それをクリックする

<img width="150" alt="image" src="https://github.com/user-attachments/assets/d7fdbfbf-2eee-4887-a3e7-b9f2ec7279d9" />

ESP-IDF の L チカのサンプルを取得し，それを動かしてみる．

C:\esp\v5.5.4 以下にサンプルプロジェクトを作成し，そこへ移動する．

```
> cd C:\esp\v5.5.4\
> cp -r .\esp-idf\examples\get-started\blink .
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

シリアルモニタ (monitor) を終了させるときは，Ctrl-] を打鍵する (コントロールキーと大カッコ閉じるを一緒に押す)．
