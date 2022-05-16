#### VM のコンパイル

マイコンで mruby/c を使う場合，マイコンの開発環境に mruby/c 関連のソースを加えて，VM をコンパイルすることになる．
本リポジトリでは，ESP32 マイコンの公式開発環境 (ESP-IDF 環境, C 言語) のソースツリーに mruby/c 関連のソースコードを
加え，C 言語と mruby/c コードを一緒にコンパイルしている．この時，メインプログラムはあくまで C 言語側である．
なお，Ruby では RubyGems, mruby では mrbgems としてそれぞれライブラリ管理の仕組みが存在するが，
mruby/c では同等な拡張ポイントはない．

本リポジトリのディレクトリ構造は，ESP-IDF の標準形に準拠している．
main 以下に C 言語のファイル，components 以下にユーザの拡張ライブラリを置くことになっているため，
mruby/c の VM を make するためのソースコードは components 以下に置いている．
また，本リポジトリ独自の mruby/c ソースを置くためのディレクトリとして mrblib を用意している．

```
   $ tree -L 4 iotex-mrubyc-esp32/

     mrubyc-template-esp32/
     ├── Makefile
     ├── components             外部リポジトリから取り込んだソースの置き場
     │   └── mrubyc              mruby/c の VM のソースなど
   ..........(中略)...............
     ├── main                   C 言語のソース置き場
     │   ├── component.mk
     │   └ mrbc_esp32_gpio.c    
     │   └ mrbc_esp32_gpio.h
   ..........(中略)...............
     │   └── main.c            メインプログラム (C 言語側)
     └── mrblib                リポジトリ独自の Ruby ソース置き場   
         ├── master.rb　　　    メインプログラム (Ruby 側)
         └── class             クラス定義
```

VM からコンパイルする場合の詳細については，ITOC のチュートリアル
([[https://www.s-itoc.jp/support/technical-support/mrubyc/mrubyc-tutorial/ESP32/]])
に詳しく書かれている．