# ESP-IDF のセットアップ (Windows11 using ESP-IDF Installation Manager (EIM))

[[Espresiff のマニュアル|https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/windows-setup.html]] を参考にして Windows11 に ESP-IDF 環境をインストールする．

## 準備

Git と Python をインストールしておく必要がある．
既にこれらがインストールされている場合は特に何もする必要
今回は Windows PowerShell を管理者権限で winget を実行する．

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
