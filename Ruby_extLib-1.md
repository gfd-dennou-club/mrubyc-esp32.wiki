# Ruby のクラス作成チュートリアル (簡易版) [Ruby のみで書く場合]

## 準備

作業ディレクトリの準備

```shell
$ mkdir -p ~ruby/test
$ cd ~ruby/test
```

## クラス定義を同一ファイル内に記述

クラス定義の最も簡単な方法は，1 つのファイル内に class 名やメソッドの定義を全て書くことである．
main1.rb に以下のように書く．

```Ruby
# クラス定義．先頭に書く．
class Greeter
  def hello     #メソッド
    puts "Hello World"
  end
end

#インスタンス作成
greeter = Greeter.new

# 繰り返し hello メソッドを実行
while true
  greeter.hello
  sleep 1
end
```

実行する．止めるときは Ctrl-c を押す．

```shell
$ ruby main1.rb
```

## クラス定義を別ファイルに記述

クラス定義は別ファイルに分けることができる．greeter.rb に以下のように書く．

```Ruby
# クラス定義．
class Greeter
  def hello     #メソッド
    puts "Hello World"
  end
end
```

メインプログラム main2.rb では，先頭でクラスの定義ファイルを require する．

```Ruby
# クラスの定義ファイルの読み込み
require "./greeter"

#インスタンス作成
greeter = Greeter.new

# 繰り返し hello メソッドを実行
while true
  greeter.hello
  sleep 1
end
```

実行．ruby コマンドの引数としてメインプログラム (main2.rb) のみ与えれば良い．
なお，止めるときは Ctrl-c を押す．

```shell
$ ruby main2.rb
```

