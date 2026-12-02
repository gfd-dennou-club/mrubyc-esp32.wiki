## 抜刀ゲーム

### 送信側

```
player_id = 1

sw = GPIO.new(22, GPIO::IN | GPIO::PULL_UP)
led = WS2813.new(27, led_count: 1)

# LED 点灯
led.write_all(r: 40, g: 40, b: 40)

sw_prev = sw.read
cooldown = 0

espnow = ESPNow.new('send', 'd4:8c:49:e8:86:68')

loop do
  sw_val = sw.read

  cooldown -= 1 if cooldown > 0

  if cooldown == 0 && sw_val != sw_prev
    if sw_val == 1
      # 抜刀
      espnow.send("#{player_id}P_DRAW")
    else
      # 納刀
      espnow.send("#{player_id}P_SHEATH")
    end

    sw_prev = sw_val
    cooldown = 20
  end

  sleep_ms(2)
end
```

### 受信側

```
espnow = ESPNow.new("recv")

loop do
  if data = espnow.recv_first
    puts data
  end
  sleep_ms(10)
end
```

## 空気砲の射的ゲーム

### 送信側
```
i2c = I2C.new()
bmp = BMP581.new(
  i2c,
  osr_t: :x1,
  osr_p: :x4
)

led = WS2813.new(27, led_count: 25)

espnow = ESPNow.new(
  "send",
  "d4:8c:49:e8:86:f0"
)

# 最大輝度になる圧力差
scale = 5.0

# 圧力差から明るさへの変換曲線
power = 5.0

# 基準圧力の追従速度
num_smooth = 64.0

# 測定周期
measurement_interval_ms = 25

# ESP-NOW送信周期
send_interval_ms = 100

# 送信判定のしきい値
threshold = 0.8

first_measurement = true
pressure_smt = 0.0

send_sum = 0.0
send_elapsed_ms = 0

loop do
  if bmp.read
    pressure = bmp.pressure

    if first_measurement
      pressure_smt = pressure
      first_measurement = false
    end

    # 基準圧力との差
    value = pressure - pressure_smt

    # hPaからPa相当へ変換し、scaleで正規化
    value_scaled =
      (value.to_f * 100.0 / scale).abs

    # 基準圧力を更新
    pressure_smt =
      ((num_smooth - 1.0) * pressure_smt + pressure) / num_smooth

    # しきい値を超えた値だけ得点として合計
    if value_scaled > threshold
      send_sum += value_scaled
    end

    send_elapsed_ms += measurement_interval_ms

    # 100msごとに合計値を1回だけ送信
    if send_elapsed_ms >= send_interval_ms
      if send_sum > 0.0
        output = "P1-T1: #{send_sum}"
        # puts output
        espnow.send(output)
      end
      send_sum = 0.0
      send_elapsed_ms = 0
    end

    # LED表示
    powered = (value_scaled**power).clamp(0.0, 1.0)
    scaled = value > 0.0 ? powered : -powered

    value_red = [0.0, scaled].max
    value_green = 0.0
    value_blue = -[0.0, scaled].min

    r = (value_red * 255).to_i & 0xFF
    g = (value_green * 255).to_i & 0xFF
    b = (value_blue * 255).to_i & 0xFF

    led.write_all(r: r, g: g, b: b)
  end

  sleep_ms(measurement_interval_ms)
end
```

### 受信側
```
espnow = ESPNow.new("recv")

elapsed_ms = 0

loop do
  count = 0

  while data = espnow.recv
    puts data
    count += 1
    break if count >= 64
  end

  sleep_ms(2)
  elapsed_ms += 2

  if elapsed_ms >= 1000
    puts "[ESP-NOW] #{espnow.stats}"
    elapsed_ms = 0
  end
end
```

実行したときに，
```
[ESP-NOW] received=2350 waiting=118 dropped=420 truncated=0
```
と出た場合は，危険な状態です。

+ waiting=118：128件のキューがほぼ満杯
+ dropped=420：すでに420件捨てている

