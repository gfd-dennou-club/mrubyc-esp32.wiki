
<!------------------------------------------------------------------------->
# ADC

汎用の電圧入力．analog to digital conversion.

## コンストラクタ
### ADC.new( pin, often, width )
* pin : GPIO PIN number
* often : set input attenuation (voltage range roughly 0.0v - 3.6v) with ATTEN_0DB, ATTEN_2DB, ATTEN_6DB, and ATTEN_11DB. 
* width : set return values across voltage range 0.0v - 1.0v with WIDTH_9BIT, WIDTH_10BIT, WIDTH_11BIT, and WIDTH_12BIT

例 
```ruby
adc1 = ADC.new( 39, ADC::ATTEN_11DB, ADC::WIDTH_9BIT ) 
     # create ADC object on ADC pin
     # set 11dB input attenuation (voltage range roughly 0.0v - 3.6v)
     # 第 2 引数: 計測可能範囲を 0 ~ 3.6 V に設定 (ADC::ATTEN_11DB).  
     # set 9 bit return values (returned range 0-511) across voltage range 0.0v - 1.0v
     # 第 3 引数: AD 変換の解像度を 12 bit => 0 ~ 3.6 V の範囲を 0 ~ 4095 を対応させて計測 (ADC::WIDTH_12BIT).
```

## 入力
### read() -> Float

ADC が出力した整数値を、物理量（通常は電圧値, 単位 mV）に変換して返します。

例 
```ruby
value = adc.read()    # read value using the newly configured attenuation and width
```

### rawread() -> Integer

ADC が出力した整数値を返します。

例 
```ruby
val = adc1.raw_read()		# value : 0 ~ 4095 (ADC::WIDTH_12BIT の場合)
```
