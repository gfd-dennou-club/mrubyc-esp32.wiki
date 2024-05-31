
ほとんどのモータドライバは，制御信号によってモータの動きを制御する．
以下の例では、制御信号を PIN1, PIN2 によって入力しているが，PIN2 には PWM を用いて実効電圧を変化させることでモータの回転速度を制御する．

```
PIN1(GPIO)  PIN2(PWM)
HIGH        HIGH        ----
HIGH        LOW         正回転
LOW         HIGH        逆回転
LOW         LOW         ----
```

例えば，PIN1 = GPIO 25, PIN2 = GPIO 26 として，以下のようなプログラムを書けば，
モーターは 100% の速度で正回転する．但し，PWM の解像度を 10 bit とする．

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