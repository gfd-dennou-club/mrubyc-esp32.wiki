## はじめに

マルチタスクのプログラムを作成する．タスクは Linux や Windows で言うと ころの「スレッド」とほぼ同じ意味である．OS がスレッドごとに CPU 時間の割り当てをコントロールし、複数のスレッドを同時的に進行させる機能またはその動作状態のことをマルチスレッドと呼ぶ．

マルチタスク機能はデフォルトの VM では対応していないので，VM を作り直す必要がある．

## マルチタスク

mrblib/ 以下に master.rb と slave.rb の 2 つのファイルを作成し， グローバル変数 $status を通して連携するように書けば良い．

以下はサーミスタ温度計で計測しつつ，温度が 30 度を超えた時に LED が点灯するプログラムである． 
[[ADC のサンプル|Samples_ADC]] と [[GPIO のサンプル|Samples_GPIO]] を組み合わせたものとなっている．

### master.rb

[[ADC のサンプル|Samples_ADC]] を若干変更する．10 秒間隔でループを回している．

```
      1 # A/D 変換 初期化
      2 adc1 = ADC.new( 39, ADC::ATTEN_11DB, ADC::WIDTH_12BIT )
      3
      4 #温度計測用変数初期化
      5 B = 3435.0
      6 To = 25.0
      7 V = 3300.0
      8 Rref = 10.0
      9
     10 #グローバル変数
     11 $status = "COLD"
     12
     13 while true
     14   count    = adc1.rawread()
     15   voltage1 = adc1.read()
     16   temp = 1.0 / ( 1.0 / B * Math.log( (V - voltage1) / (voltage1/ Rref) / Rref) + 1.0 / (To + 273.0) ) - 273.0
     17   puts "adc1 : #{voltage1} mV, #{temp} C, #{count} count"
     18
     19   if temp > 30.0
     20     $status = "HOT"
     21   else
     22     $status = "COLD"
     23   end
     24   puts $status
     25
     26   sleep(10)
     27 end
```


### slave.rb

[[GPIO のサンプル|Samples_GPIO]] を若干変更する．master.rb とは異なり，1 秒間隔でループを回している．

```
 1 sleep 2
 2
 3 led1 = GPIO.new( 13, GPIO::OUT )
 4
 5 while true
 6   puts "+++ #{$status} +++"
 7   if $status == "HOT"
 8     led1.write(1)
 9   else
10     led1.write(0)
11   end
12   sleep 1
13 end
```

### 実行

コンパイルと実行を行う. コマンドが multi-task になっていることに注意．

```
$ make multi-task
```

モニタ出力を確認する場合は，以下のコマンドを実行する．Ctrl-a k で終了できる．

```
$ screen /dev/ttyUSB0 115200
```