## 1. はじめに

本ドキュメントは OS として Windows11 を用いる場合のファームウェアの書き込み方法について述べる．
書き込みに用いるのは，マイコンメーカ (Espressif) の提供する Windows 用 GUI ツールである．Windows の管理者権限が無くても動作する．

## 2. デバイス名の確認

マイコンを USB ケーブルで接続した後，「デバイスマネージャー」を起動する．「ポート (COM と LPT)」を開き，USB Serial Port に書かれている COM* (* は数字) を確認する．
以下の例では COM10 である．

![image](https://user-images.githubusercontent.com/32918854/230893166-40a6e88f-dc2d-4751-b957-8ac13bf8cd08.png)

## 3. マイコンへのファームウェアの書き込み

### 3.1 ファームウェアの取得

本リポジトリの zip (mrubyc-esp32-master.zip) を自分のパソコンに Download する．

![image](https://github.com/gfd-dennou-club/mrubyc-esp32/assets/32918854/434255a4-b0b7-49d3-9fb7-7f838f553e53)


zip ファイルを展開し，firmware フォルダの中に複数の .bin ファイルが存在することを確認する．なお，松江高専 mruby/c 学習ボード (Matz葉がにロボコン) 用のファームウェアは，firmware/matsue-ct/ 以下に置かれているので注意されたい．

![image](https://user-images.githubusercontent.com/32918854/230895328-a22233cd-08c0-4d4a-a357-de86fc4a35b6.png)

### 3.2 書き込みツールの取得

ESP32 マイコンのメーカである espressif の Web ページから，「Support > Download > Tools」を選択すると，以下のような[ダウンロードページ (https://www.espressif.com/en/support/download/other-tools)](https://www.espressif.com/en/support/download/other-tools)が開く．
この「Flash Download Tools」を自分のパソコンにダウンロードする．

![image](https://user-images.githubusercontent.com/32918854/230893787-d29ff642-3486-4f75-8a25-4fa89922ec2f.png)

### 3.3 書き込みツールの利用

espressif のページからダウンロードした zip ファイルを展開し，flash_download_tool_XXX.exe (XXX はバージョン名) を実行する．
起動したら，最初の画面で，ChipType : ESP32, WorkMode : Develop を選択する．

![image](https://user-images.githubusercontent.com/32918854/230896122-5a87b18c-a131-41af-8422-5bf103a7d834.png)

次にツール画面で，3.1 節でダウンロードしたファームウェアの .bin ファイルを以下の図のように指定する．
COM のところは 2 節で確認した COM ポートを指定する (この例では COM10)．各 .bin ファイルを指定した行の先頭に
チェックを入れないと実際に書き込まれないので注意すること．

* bootloader.bin        @  0x1000
* mrubyc-esp32.bin      @ 0x10000
* ota_data_initial.bin  @  0xe000
* partitions.bin        @ 0x8000

![image](https://user-images.githubusercontent.com/32918854/230896444-3f39626a-3704-4802-9065-f7db4cb9e1d6.png)

準備ができたら，START ボタンをクリックする．FINISH となるまで待つ．

![image](https://user-images.githubusercontent.com/32918854/230896699-0c535809-0364-4368-a913-edcc3b7a0b43.png)

![image](https://user-images.githubusercontent.com/32918854/231022530-3e74e948-a0a7-4bc2-9624-17186d30bb2e.png)
