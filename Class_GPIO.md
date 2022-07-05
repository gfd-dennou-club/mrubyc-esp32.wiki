<!------------------------------------------------------------------------->
# GPIO

汎用デジタル入出力  

## Constructor
### GPIO.new( pin, mode, pull_mode )

+ pin : GPIO PIN number
+ mode : GPIO::IN or GPIO::OUT
+ pull_mode : use GPIO::PULL_UP if necessary

example 
```ruby
led1 = GPIO.new( 13, GPIO::OUT ) # create output pin on GPIO13
sw1  = GPIO.new( 34, GPIO::IN, GPIO::PULL_UP )  # create output pin on GPIO34 (enable internal pull-up resistor)
```

（注意）基本的にコンストラクタの引数で入出力の設定も併せて行い，実行途中は変更しないことにしている．


## 入出力方向設定
### setmode( mode, pull_mode )

+ mode : GPIO::IN or GPIO::OUT
+ pull_mode : use GPIO::PULL_UP if necessary

例 
```ruby
led1.setmode( GPIO::OUT ) # create output pin on GPIO13
sw1.setmode( GPIO::IN, GPIO::PULL_UP )  # create output pin on GPIO34 (enable internal pull-up resistor)
```

（注意）基本的にコンストラクタの引数で入出力の設定も併せて行い，実行途中は変更しないことにしている．そのため，setmode は定義されているが，ユーザが使うことはない．


## 出力
### write( value )
* value : 0 (low) or 1 (high)

例
```ruby
led1.write(1)    # set pin to "high" level
led1.write(0)    # set pin to "low" level
```

## 出力 (MicroPython 準拠)
### on()

例 (mruby/c devkit 02)
```ruby
gpio1.on()    # set pin to "high" level
```

## 出力 (MicroPython 準拠)
### off()

例 
```ruby
gpio1.off()    # set pin to "low" level
```

## 入力
### read() -> Integer

例 
```ruby
value = sw1.read()  # read from input pin (0 or 1)
```

## 入力
### value() -> Integer

例 
```ruby
value = sw1.value()  # read from input pin (0 or 1)
```

