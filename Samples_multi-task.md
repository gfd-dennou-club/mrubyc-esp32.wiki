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
1  # A/D 変換 初期化
2  adc = ADC.new( 39, ADC::ATTEN_11DB, ADC::WIDTH_12BIT )
3
4  #温度計測用変数初期化
5  B = 3435.0
6  To = 25.0
7  V = 3300.0
8  Rref = 10.0
9
10 while true
11   voltage = adc.read()
12   temp = 1.0 / ( 1.0 / B * Math.log( (V - voltage) / (voltage/ Rref) / Rref) + 1.0 / (To + 273.0) ) - 273.0
13   puts "#{voltage} mV, #{temp} K"
14   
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

[[GPIO のサンプル|Samples_GPIO]] を若干変更する．master.rb とは異なり，1 秒間隔でループを回している．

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