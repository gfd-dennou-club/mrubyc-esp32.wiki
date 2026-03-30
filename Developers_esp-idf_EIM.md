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

"Custom Installation" をクリック．

<img width="600" alt="image" src="https://github.com/user-attachments/assets/bdce8d5c-f31b-4c74-95a9-50fdf9fbed38" />

ターゲットは ESP32 のみで良い

<img width="600" alt="image" src="https://github.com/user-attachments/assets/8414acb7-18bf-4167-ae5b-fb5a29172d1d" />

Stable Release の v5.5.4 を選択する．

<img width="600" alt="image" src="https://github.com/user-attachments/assets/4a71ab44-af47-43ad-b2bd-d47cb9e641b9" />

ミラーサイトの選択はデフォルトで良い．

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6ae73a92-6f8f-42e4-8a0c-cbe52957505f" />

Select ESP-IDF Features は core のみ選択でよい

<img width="600" alt="image" src="https://github.com/user-attachments/assets/23c9e437-94fc-4ce7-99c0-3f9a5ca915ec" />

Select Tools はデフォルトでよい

<img width="600" alt="image" src="https://github.com/user-attachments/assets/704ff1b7-345e-454c-9e86-6486232bbef0" />

インストール先は C:\esp (デフォルト) にする．

インストールをスタートする．

<img width="600" alt="image" src="https://github.com/user-attachments/assets/9ff430da-48d8-4e6c-af58-0f49e2b0897b" />

インストールが進む．1 時間程度の時間がかかる．

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6251ea19-0f16-4802-8865-9d8468cc146c" />

## CLI 版でのセットアップ

最新版のインストールをするときは以下のようにする．
```
> eim install
```

特定のバージョンをインストールする場合は以下のようにする．
```
> eim install -i v5.5.1
```
