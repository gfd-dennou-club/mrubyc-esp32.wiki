# Ruby のクラス作成チュートリアル (簡易版) [C 言語で Ruby 拡張ライブラリを書く場合]

Ruby のモジュールやクラスを C 言語で書くことができる．
高速に処理したい部分を C 言語で実装することは良くあることである．

## 準備

### C コンパイラ
Ruby のコンパイルに用いたものと同じものが必要となる．バイナリパッケージ を導入した場合は，どのコンパイラでビルドされたものか知る必要があるが， UNIX 系ではたいてい gcc が使われているので，gcc パッケージをインストールしておけば良い．

### ruby.h, mkmf.rb
Ruby をソースコードから自分でビルドした場合はインストールされているが， バイナリパッケージを導入した場合は ruby.h や mkmf.rb があるか確認する必要がある．Debian (Linux) では，ruby.h や mkmf.rb は開発用パッケージで提供されているので，apt install コマンドで ruby-dev パッケージをインストールするのが簡単である．

```shell
$ sudo apt update
$ sudo apt install ruby-dev
```

## 利用する関数

### モジュールを定義する場合

モジュールを作成するには以下の関数を用いる．
```Ruby
VALUE rb_define_module(const char *name);
``` 

* 引数はモジュールの名前
  * VALUE 型構造体は Ruby のオブジェクトを格納している構造体

C 言語の関数を Ruby のモジュール関数として登録するにはいくつかの方法があるが， 以下が最も簡単である．

```c
void rb_define_module_function
        (VALUE module, const char *name, VALUE (*func)(), int argc);
```

* 第 1 引数：関数を追加するモジュールを格納したVALUE型構造体
* 第 2 引数：Ruby におけるメソッド名
* 第 3 引数：実際に呼び出す C 言語の関数を与える．関数の型は VALUE 型．
* 第 4 引数：呼び出す関数の引数の数．self というオブジェクトが第 1 引数として渡されるため、 ラッパー関数に実際に渡される引数の数はこれより 1 つ多くなる．

### クラスを定義する場合

モジュールを作成するには以下の関数を用いる．これはクラス super の下位クラス name を作成するという意味である．

```c=
VALUE rb_define_class(const char *name, VALUE super);
```

* 第 1 引数：モジュールの名前
* 第 2 引数：上位クラス
  * VALUE 型構造体は Ruby のオブジェクトを格納している構造体

C 言語の関数を Ruby のクラスメソッドとして登録する．

```C
void rb_define_method
        (VALUE class, const char *name, VALUE (*func)(), int argc);
```
* 第 1 引数：関数を追加するクラスを格納した VALUE 型構造体
* 第 2 引数：Ruby におけるメソッド名
* 第 3 引数：実際に呼び出す C 言語の関数を与える．関数の型は VALUE 型．
* 第 4 引数：呼び出す関数の引数の数．self というオブジェクトが第 1 引数として渡されるため、 ラッパー関数に実際に渡される引数の数はこれより 1 つ多くなる．

## 拡張ライブラリ作成の具体例 (1) : "Hello World"

### 準備

一番簡単な "Hello world" プログラム (hello.c) で Ruby からの呼び出し方を練習する． まずは hello.c を作成してみる．

```shell
$ mkdir -p ~/ruby/ruby-ext-1
$ cd ~/ruby/ruby-ext-1
```

C 言語で hello.c を以下のように作成する．

```C
#include <stdio.h>
void main()
{
  printf("Hello, world!\n");
}
```

作成したら，実行して動作確認する．

```shell
$ gcc hello.c
$ ./a.out
  Hello, world!
```

Hello World" プログラムの拡張ライブラリ化 (1) : モジュール版
"Hello World" プログラム (hello.c) を拡張ライブラリ化する． ここでは，C 言語で Test という名のモジュールを定義し， そこに hello というメソッドを加えることにする． hello メソッドの中身を前述の hello.c と同様な内容とする．

C 言語でモジュールを定義する場合は，以下のようにプログラム (hello.c) を書き換える．

```c hello.c {.line-number .copy}
   1 #include "ruby.h"
   2
   3 /* C 言語での "Hello World"*/
   4 void c_hello(){
   5   printf("Hello, world!\n");
   6 }
   7
   8 /* ラッパー関数 */
   9 VALUE ruby_hello(VALUE self){
  10   c_hello();
  11   return Qnil;
  12 }
  13
  14 /* 初期化 */
  15 void Init_test(){
  16   VALUE module = rb_define_module("Test");
  17   rb_define_module_function(module, "hello", ruby_hello, 0);
  18 }
```

1 行目 : ruby.h のインクルードは必須
4-6 行目：Hello World プログラムの本体.
9-12 行目：ラッパー関数
関数の型は常に VALUE
関数の引数の型は常に VALUE．第一引数の名前は self にしておくこと．
11 行目： 今は特に何も戻り値が必要でないので，Rubyの「nil」に 対応する「Qnil」という定数を与えている．
16-18 行目：ライブラリの初期化関数
Ruby はライブラリを読み込んだらまず 「Init_ライブラリ名」 という関数を実行するため，今回は Init_test とする．
関数の型は常に void
rb_define_module でモジュール名を定める
Ruby ではモジュール名の先頭は大文字にするので Test とする (一方で，ファイル名などは全部小文字で良いが)．
rb_define_module_function でメソッド名と，メソッド名に対応するラッパー関数名を登録する．
この hello.c プログラムをコンパイルする．Ruby には拡張ライブラリをコン パイルするための Makefile を作る仕組みがあるので，それを利用する． そのために，まず，必要なソースコードを 1 つのディレクトリにまとめ， 同じディレクトリに extconf.rb という名前のファイルを作る．

$ vi extconf.rb

  require "mkmf"
  create_makefile("test")
この extconf.rb では test という名前で拡張ライブラリを作るための Makefile を作成するように指示している． 次に，Makefileを作るために extconf.rb を実行し，さらに make する．

$ ls
  extconf.rb  hello.c

$ ruby extconf.rb

$ ls
  Makefile  extconf.rb  hello.c 

$ make

$ ls
  Makefile  extconf.rb  hello.c  hello.o  test.so
make した結果として，extconf.rb 内で test を作るよう指定しているので， test.so が作成される．これを Ruby から実行してみる． そのためのファイル main.rb を作成するが，test.so を使うために Ruby スクリプトの最初で require している．

$ vi main.rb

  require "./test"
  Test.hello

$ ruby main.rb

  Hello, world!   (<-- 無事に出力された)

