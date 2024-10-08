
<!------------------------------------------------------------------------->
# ADC

汎用の電圧入力．analog to digital conversion.

## コンストラクタ
### ADC.new( pin )
+ pin : GPIO PIN number


例 
```ruby
adc1 = ADC.new( 39 )    # create ADC object on ADC pin
```

## 入力
### read() -> Float

ADC が出力した整数値を、物理量（通常は電圧値, 単位 mV）に変換して返します。

例 
```ruby
value = adc.read()    # read value using the newly configured attenuation and width
```

### read_voltage()  -> Float

値を読み込み、電圧値(V)を返す。

例 
```ruby
val = adc1.read_voltage()	
```
### read()  -> Float

read_voltage のエイリアス

例 
```ruby
val = adc1.read()	
```
### read_read()  -> Integer

値を読み込み、raw値（電圧に変換前の値）を返す。

例 
```ruby
val = adc1.read_raw()		# value : 0 ~ 4095 (ADC::WIDTH_12BIT の場合)
```