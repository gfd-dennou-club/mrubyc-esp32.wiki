Welcome to the mrubyc-esp32 wiki!

# mruby/c による開発の基礎

## Ruby シリーズ

+ Ruby
  + 元祖. サーバ, PC 向け

+ mruby
  + マイコン, 組み込み向け
  + 2010年~2012年 経済産業省地域イノベーション創出研究開発事業で mruby を開発(ネットワーク応用通信研究所，福岡CSK，九州工業大学)
    + 現在は, まつもとゆきひろ氏が主にメンテナンス
  + Ruby を軽量化した実装 (実行時に必要なメモリ量 200 kb)
    + 実行時の消費メモリが少ない
  + 文法はRubyと同じ

+ mruby/c
  + 小規模マイコン, 組み込み向け
  + 2015年~ しまねソフト研究開発センター, 九州工業大学との共同研究でmruby/cを開発
  + mruby よりさらに小さな実装 (実行時に必要なメモリ量 < 64 kb)
    + RAM 削減を優先 (実行速度を捨てて)
  + 文法はRubyと同じ
    + 利用頻度が低いメソッドは実装していない
  + OS なしでも複数の Ruby プログラムを動かせる

本リポジトリは小規模マイコン ESP32 をターゲットにしているため, 必然的に mruby/c を利用している．

## mruby/c

mruby/c は以下の github リポジトリで公開されている．[[https://github.com/mrubyc/mrubyc]]

## mruby/c の文法

Ruby の基本的な文法はそのまま使えると思って良い.

### mruby/c の処理系

Ruby はインタプリタ型言語である. Ruby 1.8 までは, 行あるいは
ブロック単位でプログラムが逐次機械語プログラムに変換されながら実行されていた.
Ruby 1.9 以降は, Java と同様に, ソースコードをバイトコード
(中間コード) にコンパイルし, それを仮想マシン (Virtual Machine; VM)
で実行するような処理の流れになっている.
当然ながら mruby や mruby/c も基本的に同じような処理系になっている.

仮想マシンが独立しているので, コンパイルまでの複雑な処理と仮想マシンの実行環境を
別々にすることができる. mruby/c では, 以下のように処理をパソコンとマイコンに分ける.

+ Rubyプログラムをバイトコードにコンパイル →パソコンで行う
+ VM (Virtual machine) を使って実行 →マイコンで行う
![image](https://user-images.githubusercontent.com/32918854/168500768-438b3c14-34a8-4ed0-8556-905bbcd0317f.png)

mruby/c では Parser と Code Generator の部分 (mrbc コマンド) は mruby の実装をそのまま使用し,
VM だけ独自のコンパクトな実装を用いている.
詳細は[[mrubycで始めるオリジナルIoTデバイス作り|URL:https://magazine.rubyist.net/articles/0059/0059-
original_mrubyc_iot_device.html]]を参照のこと.

