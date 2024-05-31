# モータドライバ

ほとんどのモータドライバは，制御信号によってモータの動きを制御する．
以下のように制御信号を PIN1, PIN2 によって与えることによってモータの動作を制御できる．

```
PIN1        PIN2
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