# はじめに
mruby/c にて対応している Ruby のクラスについては下記公式 URL をご参照ください．
https://www.s-itoc.jp/activity/research/mrubyc/mrubyc_docs/library

本リポジトリで定義しているクラスは，mruby/c 開発者が公開している [[mruby/c IO API 仕様提案書|https://github.com/mrubyc/dev/blob/master/mrubyc_io_api.md]] (https://github.com/mrubyc/dev/blob/master/mrubyc_io_api.md) に準拠しています．

また，一部のクラスには，micropython 準拠のメソッドを定義しています．

<!------------------------------------------------------------------------->
# 目次

+ [GPIO](#GPIO)
+ [PIN](#PIN)
+ [PWM](#PWM)
+ [ADC](#ADC)
+ シリアル通信
  + [UART](#UART)
  + [I2C](#I2C)
  + [SPI](#SPI)
+ Wi-FI

<!------------------------------------------------------------------------->
# GPIO

汎用デジタル入出力  

## Constructor
### GPIO.new( pin, mode, pull_mode )

+ pin : GPIO PIN number
+ mode : GPIO::IN or GPIO::OUT
+ pull_mode : use GPIO::PULL_UP if necessary

example 
```
led1 = GPIO.new( 13, GPIO::OUT ) # create output pin on GPIO13
sw1  = GPIO.new( 34, GPIO::IN, GPIO::PULL_UP )  # create output pin on GPIO34 (enable internal pull-up resistor)
```

（注意）基本的にコンストラクタの引数で入出力の設定も併せて行い，実行途中は変更しないことにしている．


## 入出力方向設定
### setmode( mode, pull_mode )

+ mode : GPIO::IN or GPIO::OUT
+ pull_mode : use GPIO::PULL_UP if necessary

例 
```
led1.setmode( GPIO::OUT ) # create output pin on GPIO13
sw1.setmode( GPIO::IN, GPIO::PULL_UP )  # create output pin on GPIO34 (enable internal pull-up resistor)
```

（注意）基本的にコンストラクタの引数で入出力の設定も併せて行い，実行途中は変更しないことにしている．そのため，setmode は定義されているが，ユーザが使うことはない．


## 出力
### write( value )
* value : 0 (low) or 1 (high)

例
```
led1.write(1)    # set pin to "high" level
led1.write(0)    # set pin to "low" level
```

## 出力 (MicroPython 準拠)
### on()

例 (mruby/c devkit 02)
```
gpio1.on()    # set pin to "high" level
```

## 出力 (MicroPython 準拠)
### off()

例 (mruby/c devkit 02)
```
gpio1.off()    # set pin to "low" level
```

## 入力
### read() -> Integer

例 
```
value = sw1.read()  # read from input pin (0 or 1)
```

## 入力
### value() -> Integer

例 
```
value = sw1.value()  # read from input pin (0 or 1)
```

## IRQ handler
GPIO.irq(callback)
+ callback : function created by user

GPIO.setpullmode( mode )
+ mode : GPIO::PULL_HOLD or nil

example
```
   led1 = GPIO.new( 13, GPIO::OUT )
   sw1  = GPIO.new( 34, GPIO::IN, GPIO::PULL_UP )
   sw2  = GPIO.new( 35, GPIO::IN, GPIO::PULL_UP )

   # スイッチ１にIRQを登録し、スイッチ１に変更があるたびにcallback関数が呼ばれるようにする
   callback = Proc.new { |p|
     print(p)
     puts("called")
   }
   sw1.irq(callback)

   while true
     # スイッチ１の値に応じてLED1の出力を切り替える
     if (sw1.read == 1)
       led1.write(1)
     else
       led1.write(0)
     end

     # スイッチ２がONであれば、LED1をホールドモード(解除されるまで対象の値が動かない)にする
     # OFFであれば、ホールドモードを解除する
     if(sw2.read == 1)
       led1.setpullmode(GPIO::PULL_HOLD)
     else
       led1.setpullmode(nil)
     end
     sleep 1
   end
```
<!------------------------------------------------------------------------->
# PIN 

汎用デジタル入出力．役割やメソッドは GPIO と同じ．MicroPython 準拠.


<!------------------------------------------------------------------------->
# PWM

パルス幅変調(Pulse Width Modulation)．
デフォルトのタイマーは 10 bit です．

## コンストラクタ
### PWM.new( pin )
+ pin : GPIO PIN number

例 
```
pwm1 = PWM.new( 15 )     # create PWM object from a GPIO 15
```

## 周波数を指定する方法

### frequency( n )
指定した周波数の信号を出力します。最大値は利用する機器に依存します。0を指定すると出力を停止します。
```
pwm1.frequency(1000)         # set frequency
```

### freq (n)  (MicroPython 準拠)
指定した周波数の信号を出力します。最大値は利用する機器に依存します。0を指定すると出力を停止します。
```
pwm1.freq(1000)         # set frequency
```

### duty( n )
デューティー比を、0（全オフ）から1023（全オン）までで指定します。

例 
```
pwm.duty( 512 )        # 50%
```

## 周期を指定する方法

### period_us( n )
周期を指定して信号を出力します。単位はマイクロ秒 (uS) です。
最大値は利用する機器に依存します。0を指定すると出力を停止します。

例 
```
pwm.period_us( 2273 )   # 440Hz
pwm.duty( 512 )         # 50%
```

## PWM 無効化
### deinit()

例 
```
pwm.deinit 
```

<!------------------------------------------------------------------------->
# ADC

汎用の電圧入力．analog to digital conversion.

## コンストラクタ
### ADC.new( pin, often, width )
* pin : GPIO PIN number
* often : set input attenuation (voltage range roughly 0.0v - 3.6v) with ATTEN_0DB, ATTEN_2DB, ATTEN_6DB, and ATTEN_11DB. 
* width : set return values across voltage range 0.0v - 1.0v with WIDTH_9BIT, WIDTH_10BIT, WIDTH_11BIT, and WIDTH_12BIT

例 
```
adc1 = ADC.new( 39, ADC::ATTEN_11DB, ADC::WIDTH_9BIT ) 
     # create ADC object on ADC pin
     # set 11dB input attenuation (voltage range roughly 0.0v - 3.6v)
     # 第 2 引数: 計測可能範囲を 0 ~ 3.6 V に設定 (ADC::ATTEN_11DB).  
     # set 9 bit return values (returned range 0-511) across voltage range 0.0v - 1.0v
     # 第 3 引数: AD 変換の解像度を 12 bit => 0 ~ 3.6 V の範囲を 0 ~ 4095 を対応させて計測 (ADC::WIDTH_12BIT).
```

## 入力
### read() -> Float

ADC が出力した整数値を、物理量（通常は電圧値）に変換して返します。

例 
```
value = adc.read()    # read value using the newly configured attenuation and width
```

### rawread() -> Integer

ADC が出力した整数値を返します。

例 
```
val = adc1.raw_read()		# value : 0 ~ 4095 (ADC::WIDTH_12BIT の場合)
```



<!------------------------------------------------------------------------->
# シリアル通信 UART
UARTシリアルインターフェースを扱います。

## コンストラクタ
### UART.new( machine dependent parameters )

例 (mruby/c devkit 02)
```
uart1 = UART.new( 1 )	# param: grove pin number.
```

## 出力
### write( string )
指定された文字列を出力します。

例 (mruby/c devkit 02)
```
uart1.write("Output string¥r¥n")
```

## 入力
### read( n_bytes ) -> String, Nil
指定されたバイト数のデータを読み込みます。指定されたバイト数のデータが到着していない場合、nilを返します。

例 (mruby/c devkit 02)
```
val = uart1.read( 10 )
```

（参考）通常、データが到着していなければブロックする方式が一般的ですが、mruby/cで作るアプリケーションの場合、あえてブロックしない方式としたほうがプログラミングしやすかったので、そのような仕様になっています。


### read_nonblock( maxlen ) -> String
指定されたバイト数のデータを読み込みます。指定されたバイト数のデータが到着していない場合、到着している分のデータを返します。

例 (mruby/c devkit 02)
```
val = uart1.read_nonblock( 1024 )
```

### gets()
文字列を一行読み込みます。実際には受信キュー内の "\n" までのバイト列を返します。
受信キューに "\n" が無い場合、nilを返します。

例 (mruby/c devkit 02)
```
val = uart1.gets()
```

（参考）受信キューより長い文字列を受信した場合、gets()では処理できません。その場合、受信キューを大きくしたファームウェアを用意する必要があります。


## その他
### clear_tx_buffer()
読み込みバッファをクリアします。

例 (mruby/c devkit 02)
```
uart1.clear_tx_buffer()
```

### clear_rx_buffer()
書き込みバッファをクリアします。

例 (mruby/c devkit 02)
```
uart1.clear_rx_buffer()
```

<!------------------------------------------------------------------------->

# I2C
I2C シリアルインターフェースを扱います。

## コンストラクタ
### I2C.new( scl, sda, port, freq )

+ scl: SCL PIN
+ sda: SDA PIN
+ port: port (default 0)
+ freq: frequency (default 40000)

例 (mruby/c devkit 02)
```
i2c = I2C.new(22,21)
```

## 出力
### I2C.write( i2c_adrs_7, [data1, data2,...] )
+ i2c_adrs_7: I2C address
+ [data1, data2, ...]: data array
​
指定されたバイトを順次出力します。

例 (mruby/c devkit 02)
```
i2c.write( i2c_ADRS_7, 0x02, 0x16, 0x00 )
```

### write( i2c_adrs_7, "string" ) (!未定義)
指定された文字列を出力します。

例
```
i2c.write( ADRS, "string" )
```

## 入力
### read( i2c_adrs_7, read_bytes, *params ) -> String   (未定義)
指定されたバイト数のデータを読み込みます。指定されたバイト数のデータが到着していない場合、ブロックします。  
paramsを指定することで、read前にparamsを出力します。すなわち、以下のシーケンスとなります。

```
	(S) - ADRS7 (W)(A) - [params ...] - (Sr) - ADRS7 (R)(A) - data_1 (A)... data_n (A|N) - (P)
	S : Start condition	P : Stop condition
	Sr: Repeated start condition
	A : Ack	N : Nack
```

例 (mruby/c devkit 02)
```
s = i2c.read( ADRS, 2, 0xfe )		# 0xfeレジスタから2バイト取得


### I2C.read_integer( i2c_adrs_7, read_bytes ) -> integer
* i2c_adrs_7: I2C address
* read_bytes: read_bytes (integer)


例 
```
s = i2c.read_integer( ADRS, 2) #指定されたバイト数のデータを読み込む.
```

<!------------------------------------------------------------------------->
# SPI
SPIシリアルインターフェースを扱います。

## コンストラクタ
### SPI.new( machine dependent parameters )

例 (mruby/c devkit 02)
```
spi = SPI.new()
```

## 出力
### write( data1, data2,... )
指定されたバイトを順次出力します。

例 (mruby/c devkit 02)
```
spi.write( 0x02, 0x16, 0x00 )
```

### write( "string" )
指定された文字列を出力します。

例 (mruby/c devkit 02)
```
spi.write( "string" )
```

## 入力
### read( read_bytes )  -> String
指定されたバイト数のデータを読み込みます。

#### 戻り値

例 (mruby/c devkit 02)
```
s = spi.read( 2 )
```

## 汎用転送
### transfer( [d1, d2,...], recv_size ) -> String
d1,d2...を送信し、その後recv_size分の 0x00 を送信します。  
戻り値は、受信した長さ recv_size バイトの文字列となります。

