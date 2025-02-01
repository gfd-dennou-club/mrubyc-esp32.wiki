
![fae5144e-2775-46d7-9085-67ab737b1cb4_600x450](https://github.com/user-attachments/assets/ec235b54-8193-4f3a-bb4c-694ffa661680)

== サンプル

以下，GPIO 13 に接続した PIR モーションセンサーで検知した場合に LED (GPIO 12) を光らせる例．

```ruby
led1 = GPIO.new( 12, GPIO::OUT )
sw1  = GPIO.new( 13, GPIO::IN | GPIO::PULL_UP )

loop do
  if (sw1.read == 1) #スイッチのピンの値がローレベルの時
    led1.write(1)       # LED のピンの値をハイレベルに
  else
    led1.write(0)       # LED のピンの値をローレベルに
  end

  sleep 1
end
```