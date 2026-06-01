## 0. はじめに

以下は Web Serial API に対応したブラウザ (chrome など) 上で，mruby/c コードを作成して実行するための手順を記す．

## 1. ファームウェアの書き込み

マイコンに mruby/c for ESP32 ライブラリのファームウェアの書き込みをしていない場合は，
以下の Web からファームウェアを書き込んでください．
USB ケーブルで PC とマイコンを接続した後に「接続＆書き込み開始」をクリックしてください．

+ https://ceres.epi.it.matsue-ct.ac.jp/esp32/

## 2. Hello World の実行 (テキストコーディング)

[mruby/c エディタ](https://ceres.epi.it.matsue-ct.ac.jp/ruby/) を起動し，以下のようなプログラムを書く．

![image](https://user-images.githubusercontent.com/32918854/230899351-7cbd3bae-6015-499c-9c25-fd507c7264b2.png)

書き終わったら，「コンパイル」をクリックする．するとページ遷移して書き込みツールが表示される．

![image](https://github.com/user-attachments/assets/65bfdbbb-ee6e-471f-ac67-b93c08ce231b)


[1] 「接続」ボタンを押し，"USB Serial Port" を選択する．

[2] マイコンボード上の EN スイッチを押す．

[3] 「書き込み」ボタンがクリックできるようになるので，それをクリックする．

![image](https://github.com/user-attachments/assets/47ef066f-0013-4395-b57f-3a79513aac2c)

[4] +DONE と出たら書き込み終了．

![image](https://github.com/user-attachments/assets/b4d8c390-ef54-433b-9f6a-6428df5bcaee)

[5] マイコンの出力を表示する場合は，「実行」ボタンを押す．

![image](https://github.com/user-attachments/assets/a0451a31-e39f-4b58-935d-dc5f139f9c9a)

[6] パソコンからマイコンボードを外す場合は「切断」ボタンを押す．

### TIPS

* 書き込みが「失敗」と出た場合は，再度「書き込み」ボタンをクリックしてください．

## Visual Studio Code でプログラミングしたい場合は

VScode から Web 書き込みツール (kaniwriter) を呼び出すための拡張モジュールをインストールしてください．
適当なRubyファイルを開くと右上に▷ が表示され，それをクリックするとブラウザで kaniwriter が開きます．

最新版: https://github.com/poporonnet/kaniwriter-vscode/releases

## 3. Hello World の実行 (ブロックプログラミング)

スモウルビーをマイコン向けに改良した [SmT](https://ceres.epi.it.matsue-ct.ac.jp/smt/) を起動し，プログラムを書いてみてください．左下の拡張機能から「Tools」，「マイコン(汎用)」を選んでください．
プログラムを作成したら，「緑の旗」をクリックしてください．それ以降の操作は前節 (2. Hello World の実行 (テキストコーディング)) と同じです．

![image](https://github.com/user-attachments/assets/6a9da8e5-8752-4d41-92dc-68afee7589a6)
