## はじめに

マルチタスクのプログラムを作成する．タスクは Linux や Windows で言うと ころの「スレッド」とほぼ同じ意味である．OS がスレッドごとに CPU 時間の割り当てをコントロールし、複数のスレッドを同時的に進行させる機能またはその動作状態のことをマルチスレッドと呼ぶ．

## マルチタスク

mrblib/ 以下に master.rb と slave.rb の 2 つのファイルを作成し， グローバル変数 $status を通して連携するように書けば良い．

以下はサーミスタ温度計で計測しつつ，温度が 30 度を超えた時に LED が点灯するプログラムである． 
[[ADC のサンプル|Samples_ADC]] と [[GPIO のサンプル|Samples_GPIO]] を組み合わせたものとなっている．

### master.rb

[[ADC のサンプル|Samples_ADC]] を若干変更する．

```
1  # coding: utf-8
2  # A/D 変換 初期化
3  adc1 = ADC.new( 39, ADC::ATTEN_11DB, ADC::WIDTH_12BIT ) 
4  adc2 = ADC.new( 4, ADC::ATTEN_11DB, ADC::WIDTH_12BIT ) 
5  
6  #温度計測用変数初期化
7  B = 3435.0
8  To = 25.0
9  V = 3300.0
10 Rref = 10.0
11 
12 #グローバル変数
13 $status = "COLD"
14 
15 while true
16   voltage1 = adc1.read()
17   voltage2 = adc2.read()
18   temp = 1.0 / ( 1.0 / B * Math.log( (V - voltage1) / (voltage1/ Rref) / Rref) + 1.0 / (To + 273.0) ) - 273.0
19   puts "adc1 : #{voltage1} mV, #{temp} °C"
20   puts "adc2 : #{voltage2} mV"
21 
22   if temp > 30.0
23     $status = "HOT"
24   else
25     $status = "COLD"
26   end
27   puts $status
28   
29   sleep 1
30 end
```


### slave.rb

[[GPIO のサンプル|Samples_GPIO]] を若干変更する．

```
1 
2  sleep 2
3 
4  led1 = GPIO.new( 13, GPIO::OUT )
5 
6  while true
7    if $status == "HOT"
8      led1.write(1)
9      p "hot"
10   else
11     led1.write(0)
12   end
13   sleep 1
14 end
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