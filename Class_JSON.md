# JSON

JSON パーサー

## プリティプリント

### json.pretty_generate


例
```ruby
str = '{ "Ocean": { "Squid":10, "Octopus":8 } }'
json = JSON.parser(str)
p json.pretty_print
```

表示
```ruby
{
  "Ocean": {
    "Squid": 10,
    "Octopus": 8
  }
}
```

## ハッシュ化

### json = JSON.parser(str)

JSON 文字列を解析してハッシュ化する

例
```ruby
str = '{ "Ocean": { "Squid":10, "Octopus":8 } }'
json = JSON.parser(str)
p json
```

### json = JSON.parser_first(str)

途中で切れた JSON 文字列から，先頭の要素だけ取り出す

例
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
```

## JSON 文字列化

### str = JSON.generate(data)

JSON 文字列を解析してハッシュへ化する

例
```ruby
str = '{ "Ocean": { "Squid":10, "Octopus":8 } }'
json = JSON.parser(str)
p json
```

### Time.sync_ntp ( ntp_server )

NTP サーバを使って時刻合わせをする．一度行えば，マイコンは定期的に NTP サーバと同期を取る．

例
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

例
```ruby
data = {
  "station" => "Matsue",
  "temperatures" => [23.4, 23.5, 23.6]
}
str = JSON.generate(data)
puts str
```

例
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
