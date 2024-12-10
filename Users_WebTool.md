## 1. はじめに

以下は Web Serial API に対応したブラウザ (chrome など) 上で，mruby/c コードを作成して実行するための手順を記す．

マイコンに mruby/c for ESP32 ライブラリのファームウェアの書き込みをしていない場合は，
以下の手順書を用いてファームウェアを書き込みしてください

+ [[ファームウェアの書き込み (Windows11)|Users_ファームウェアの書き込み_Windows11]]
+ [[ファームウェアの書き込み (Linux)|Users_ファームウェアの書き込み_Linux]]

## 2. Hello World の実行 (テキストコーディング)

[mruby/c エディタ](https://ceres.epi.it.matsue-ct.ac.jp/ruby/) を起動し，以下のようなプログラムを書く．

![image](https://user-images.githubusercontent.com/32918854/230899351-7cbd3bae-6015-499c-9c25-fd507c7264b2.png)

書き終わったら，「コンパイル」をクリックする．するとページ遷移して書き込みツールが表示される．

![image](https://github.com/user-attachments/assets/86e7c06d-22fb-4cbd-9b47-594188de6543)

[1] 「接続」ボタンを押し，"USB Serial Port" を選択する．

[2] マイコンボード上の EN スイッチを押す．

[3] 「書き込み」ボタンがクリックできるようになるので，それをクリックする．

![image](https://github.com/user-attachments/assets/a95ab8c4-5904-431e-a0d9-8526c94e2ae3)

[4] +DONE と出たら書き込み終了．

![image](https://github.com/user-attachments/assets/78d5d34e-7110-4207-8a5b-192a6e1c120b)

[5] マイコンの出力を表示する場合は，「実行」ボタンを押す．

![image](https://github.com/user-attachments/assets/f604c899-8823-44f3-acae-3cc91e541f34)

[6] パソコンからマイコンボードを外す場合は「切断」ボタンを押す．

### TIPS

* 書き込みツールの「接続」ボタンをクリックした後に，「> try to enter command mode...」というメッセージが表示されない場合は，書き込みツールのタブを閉じて，マイコンと PC をつなぐケーブルをつなぎ直してください．再度，書き込みを実行してください．
* 「書き込み」ボタンは，色が変わってから 2 秒程度待ってからクリックしてください．色が変わった直後にクリックすると書き込みツールがハングアップすることがあります．
* 「書き込み」ボタンをクリックしてから，画面に「 > clear 」と出て動作が止まることがたまにあります．その場合は，F5 キーや Ctrl-r (コントロールキーと r を一緒に押す) で，書き込みツールを再読み込みして下さい．


## 3. Hello World の実行 (ブロックプログラミング)

スモウルビーをマイコン向けに改良した [SmT](https://ceres.epi.it.matsue-ct.ac.jp/smt/) を起動し，プログラムを書いてみてください．左下の拡張機能から「Tools」，「マイコン(汎用)」を選んでください．
プログラムを作成したら，「緑の旗」をクリックしてください．それ以降の操作は前節 (2. Hello World の実行 (テキストコーディング)) と同じです．

![image](https://github.com/user-attachments/assets/6a9da8e5-8752-4d41-92dc-68afee7589a6)
