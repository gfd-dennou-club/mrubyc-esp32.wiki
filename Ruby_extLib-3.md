# C 言語で mruby/c 拡張ライブラリの作成

## ESP-IDF サンプル + mruby/c 

ESP-IDF のサンプルをコピーして，それを作業用プロジェクトとする．

```shell
$ cp -r ~/esp/esp-idf/examples/get-started/hello_world ./mrubyc-hello_world
$ cd mrubyc-hello_world/
```

ESP-IDF では，components ディレクトリ以下に読み込むソースを置き，
そのソースディレクトリ内にコンパイル方法を指示する component.mk ファイルを置くのが流儀である． 
そのため，components ディレクトリを作成し，そこに mrubyc のソースを git clone する．
なお，mruby-3.1.0 を使うので，mrubyc のブランチは release3.1 とすること．

```shell
$ mkdir components
$ cd components
$ git clone -b release3.1 https://github.com/mrubyc/mrubyc.git
```

mrubyc/component.mk に make するためのルールを指定する．

```shell
$ vi mrubyc/component.mk 
```

mrubyc/component.mk の中身は以下のようにする．

```ruby: mrubyc/component.mk
CFLAGS = -mlongcalls -DMRBC_USE_HAL_ESP32
COMPONENT_ADD_INCLUDEDIRS := src
COMPONENT_SRCDIRS := src
```

hal (Hardware Abstraction Layer) はマイコンの種類に依存するので， src 以下の hal_esp32/hal.[c,h] (ESP32 用) を main/hal.[c,h] へリネームする． 

```shell
$ cd ../main
$ ln -s ../components/mrubyc/src/hal_esp32/hal.* .
```

mrubyc ディレクトリ内のソースがコンパイルされるか確かめる (この段階ではメインプログラムは編集していない)．

```shell
$ cd ..     (このコマンドで ~/ruby-extlib/mrubyc-hello_world へ移動するはずである)
$ make
$ make flash monitor
```

マウスで make monitor のログをスクロールして， "CC build/mrubyc/src/mrblib.o" のような出力があるか確認する． さらに，build/mrubyc/src/ 以下にオブジェクトファイルが作成されていることを確認する．