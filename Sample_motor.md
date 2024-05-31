
ほとんどのモータドライバは，制御信号によってモータの動きを制御する．
以下の例では、制御信号を GPIO 25, 33 で入力している．

```25(GPIO)   26(PWM) ```
```HIGH       HIGH        ----```
```HIGH       LOW         正回転```
```LOW        HIGH        逆回転```
```LOW        LOW         ----```



motor1 = GPIO.new(25, GPIO::OUT)
motor1_pwm = PWM.new(26, ch=0)
motor2 = GPIO.new(32, GPIO::OUT)
motor2_pwm = PWM.new(33, ch=1)

motor1_pwm.duty( 1000  )
motor1.write(1)
sleep( 0.01 )
motor1_pwm.duty( 1000  )
motor1.write(1)
sleep( 0.01 )
***
