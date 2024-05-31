# Matz 葉がにロボ
![matz-ba-gani-robot2](https://github.com/gfd-dennou-club/mrubyc-esp32/assets/32918854/38f68d07-60d7-4078-80c6-fb6fedb16d69)

## ピン配置

* モーター (右)： GPIO 25, 26
* モーター (左)： GPIO 32, 33
* サーボモータ： GPIO 27, 14
* ライトセンサ： GPIO 36, 34, 35, 2


## モータドライバ

ほとんどのモータドライバは，制御信号によってモータの動きを制御しており，
以下のように制御信号を PIN1, PIN2 によって与えることによってモータの動作を制御できる．

```
PIN1        PIN2
--------------------------------------
HIGH        HIGH        stop
HIGH        LOW         正回転
LOW         HIGH        逆回転
LOW         LOW         stop
```

Matz 葉がにロボコンで使っているモータドライバでは，PIN1 = GPIO 25, PIN2 = GPIO 26 として，
PIN2 が PWM モードになっている．モーターは 100% の速度で正回転させるためには以下のように書く．但し，PWM の解像度を 10 bit とする．

```
motor1 = GPIO.new(25, GPIO::OUT)
motor1_pwm = PWM.new(26, ch=0)

motor1.write(1)
motor1_pwm.duty( 0  )
```

モーターを 100% の速度で逆回転させる場合には以下のように書く．

```
motor1 = GPIO.new(25, GPIO::OUT)
motor1_pwm = PWM.new(26, ch=0)

motor1.write(0)
motor1_pwm.duty( 1024 )
```

## サーボモータ

サーボモーターからは3本の端子が出ており，赤は電源のプラス，黒あるいは茶色はグランド（電源のマイナス）に接続する．オレンジあるいは黄色には制御信号を接続する．

サーボモータを制御するためには周期を 20 ms (周波数 50 Hz) にするのが基本だが，50 ~ 100 Hz 程度は許容される．またパルス幅は 1 ms から2 ms の間で変化させ，パルス幅が 1 ms の時にサーボモーターの軸の角度が 0 度となる．また 2 ms の時にサーボモーターの軸の角度は 180 度となる．半分の 1.5 ms の時は 90 度となる．この様にパルス幅を微妙に変えることによって，サーボモーターの軸の角度を 0 度から 180 度の間で制御することができる．

![servo](https://github.com/gfd-dennou-club/mrubyc-esp32/assets/32918854/95121a70-b6b7-4d6b-8266-81a8d706ef26)


```
servo27 = PWM.new(27, ch=3)
servo27.freq( 80 )   # 50 でエラーが出るときはちょっと大きくしておく

servo27.duty( 80 ) # 0 度に
sleep 3
servo27.duty( 120 ) # 約 90 度に
sleep 0.1
servo27.deinit  # PWM 停止
```

## ライトセンサ

Matz 葉がにロボで使っているライトセンサは ADC で値を得る．ADC の生データ (rawread) をそのまま取得して使えば良い．

```
lux36 = ADC.new(36, ADC::ATTEN_11DB, ADC::WIDTH_12BIT)

lux36.rawread
```

