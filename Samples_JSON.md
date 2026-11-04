## 一般的な利用例

プログラム例
```ruby
str = '{ "Ocean": { "Squid":10, "Octopus":8 } }'

json = JSON.parser(str)

p json
p json["Ocean"]["Squid"]

puts json.pretty_generate

str2 = JSON.generate(
  {
    "Ocean" => {
      "Squid" => 10,
      "Octopus" => 8
    }
  }
)

puts str2
```

出力例
```
{"Ocean"=>{"Squid"=>10, "Octopus"=>8}}
10
{
  "Ocean": {
    "Squid": 10,
    "Octopus": 8
  }
}
{"Ocean":{"Squid":10,"Octopus":8}}
```

## 途中で切れたJSONの利用例

プログラム例
```ruby
str = <<JSON
{
  "first": {
    "temp": [23.4, 0],
    "humidity": 94
  },
  "second": {
    "temp": [23
JSON

json = JSON.parser_first(str)

p json
puts json.pretty_generate
```

出力例
```
{
  "first": {
    "temp": [
      23.4,
      0
    ],
    "humidity": 94
  }
}
```

## HashをJSONへ変換

プログラム例
```ruby
data = {
  "Ocean" => {
    "Squid" => 10,
    "Octopus" => 8
  }
}

str = JSON.generate(data)

puts str
```

出力例
```
{"Ocean":{"Squid":10,"Octopus":8}}
```

## 配列を含むデータを JSON へ変換

プログラム例
```ruby
data = {
  "station" => "Matsue",
  "temperatures" => [23.4, 23.5, 23.6]
}

str = JSON.generate(data)

puts str
```

出力例
```
{"station":"Matsue","temperatures":[23.4,23.5,23.6]}
```

## 数値、真偽値、nil を含むデータを JSON へ変換

プログラム例
```ruby
data = {
  "temperature" => 23.4,
  "humidity" => 94,
  "raining" => false,
  "valid" => true,
  "error" => nil
}

str = JSON.generate(data)

puts str
```

出力例
```
{"temperature":23.4,"humidity":94,"raining":false,"valid":true,"error":null}
```

## 気象庁から温度データ取得
```
wlan = WLAN.new()
wlan.connect("SugiyamaLab", "matsue-ct.ac.jp")  # 自分の環境に合わせて設定．2.4GHz帯を使うこと．

# ネットワークパラメタを表示
puts wlan.ifconfig  # 全パラメタ
puts wlan.ip        # IP アドレス
puts wlan.mac       # MAC アドレス

# 同期
Time.sync_ntp("ntp.nict.jp")  
#Time.sync_ntp()  #デフォルトの NTP サーバに接続する場合はサーバ名を省略可

# 観測点
pointID = 68132

loop do
    puts "時刻更新"
    time = Time.now
#    puts time.datetime
#    p time.year, time.mon, time.mday, time.wday, time.hour, time.min, time.sec, time.msec
    year2 = time.year
    year2 += 2000 if year2 < 100
    hour2 = time.hour / 3 * 3
    str_date = sprintf(
        "%04d%02d%02d_%02d",
        year2,
        time.mon,
        time.mday,
        hour2
    )    
    p str_date

    if ( wlan.connected? ) #通信が確立していたら
        url = "https://www.jma.go.jp/bosai/amedas/data/point/#{pointID}/#{str_date}.json"
        response = HTTP.get( url )
        puts url
        puts response

        begin
            json = JSON.parser_first(response)
            json.each do |observation_time, observation|
            temp_data = observation["temp"]

            if temp_data == nil || temp_data[0] == nil
                puts "気温は欠測です"
            else
                temperature = temp_data[0]
                quality = temp_data[1]

                puts "観測時刻: #{observation_time}"
                puts "気温: #{temperature} C"
                puts "品質情報: #{quality}"
            end
        end

        rescue => e
            puts "JSON解析エラー"
            puts e
        end
        break
    end

    sleep 10
end
puts "PROGRAM FINISHED"
```