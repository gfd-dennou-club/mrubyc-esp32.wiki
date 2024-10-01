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

![image](https://user-images.githubusercontent.com/32918854/230898602-f3d7fe17-b50b-43c7-9c07-f3ef25a3b876.png)

「書き込み」ボタンを押すとウィンドウが開くので，マイコンの接続されたポートを選択する．自動的にプログラムの書き込みが始まる．Serial Close と表示されれば OK.
もし，書き込み失敗と出た場合は，ケーブルをさし直して再度実行してみてほしい．

![image](https://user-images.githubusercontent.com/32918854/230898957-cab1b0c9-2568-4089-9f45-fc8f16edac7a.png)

マイコンの出力を確認する場合は，「Debug」ボタンをクリックしてマイコンの接続されたポートを選択するとよい．
マイコンからの出力が表示される

![image](https://user-images.githubusercontent.com/32918854/230899160-8a3d0c3e-f4c9-4fd4-b2ee-5bddee935c78.png)

## 3. Hello World の実行 (ブロックプログラミング)

スモウルビーをマイコン向けに改良した [SmT](http://pluto.epi.it.matsue-ct.jp:8601) を起動し，プログラムを書いてみてください．
プログラムを作成したら，メニューの「ファイル」> 「マイコンに書き込む」を選んでください．それ以降の操作は前節 (2. Hello World の実行 (テキストコーディング)) と同じです．

![image](https://github.com/gfd-dennou-club/mrubyc-esp32/assets/32918854/5b759f66-6dd6-415b-a5ae-8baff4e1a956)
