# ESP-IDF のセットアップ (Windows11 using ESP-IDF Installation Manager (EIM))

[[Espresiff のマニュアル|https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/windows-setup.html]] を参考にして Windows11 に ESP-IDF 環境をインストールする．

## 準備

Git と Python をインストールしておく必要がある．今回は Windows PowerShell を管理者権限で winget を実行する．

```
> winget.exe install Git.Git 
> winget.exe install Python
```

## EIM (ESP-IDF Installation Manager) のインストール

以下の 3 つのどれかを使って EIM をインストールする．

+ [[Espressif のインストールページ|https://dl.espressif.com/dl/eim/]]からダウンロードしてインストール
+ Winget を利用 (Windows PowerShell を管理者権限で実行，GUI 版)
```
> winget install Espressif.EIM
```
+ Winget を利用 (Windows PowerShell を管理者権限で実行，CLI 版)
```
> winget install Espressif.EIM-CLI
```

## GUI 版でのセットアップ

EIM を起動し，"Start Installation (or New Installation)" をクリック
<img width="600" alt="image" src="https://github.com/user-attachments/assets/50f874c8-264f-4898-8bee-8342a82dd931" />

"Start Easy Installation" をクリック
<img width="600" alt="image" src="https://github.com/user-attachments/assets/7f326810-84c8-4b10-9a37-cc423b385320" />

"Start Installation" をクリック．約 3.5 GB の容量が必要となる．デフォルトでは C ドライブ直下に esp フォルダが作られ，そこにインストールされる．
<img width="600" alt="image" src="https://github.com/user-attachments/assets/bdce8d5c-f31b-4c74-95a9-50fdf9fbed38" />

インストールが進む．20~30 分程度の時間がかかる．
<img width="794" height="600" alt="image" src="https://github.com/user-attachments/assets/ec24f70c-7276-44f2-b253-6801b2fb7f91" />


## CLI 版でのセットアップ

最新版のインストールをするときは以下のようにする．
```
> eim install
```

特定のバージョンをインストールする場合は以下のようにする．
```
> eim install -i v5.5.1
```
