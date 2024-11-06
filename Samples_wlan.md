## はじめに

WLAN クラスのメソッドについては，[[Class_WLAN]] を参照されたい．


## Wi-Fi の接続

src/master.rb を以下のように編集する．make monitor でネットワークパラメタが表示されることを確認する.

```ruby
wlan = WLAN.new('STA')
wlan.connect("essid", "pass")

# ネットワークパラメタを表示
puts wlan.ifconfig  # 全パラメタ
puts wlan.ip        # IP アドレス
puts wlan.mac       # MAC アドレス

# Web ページ表示
HTTP.get( "https://www.gfd-dennou.org/" )
#HTTP.get( "https://www.gfd-dennou.org/", user:<ユーザ名>, passwd:<パスワード> )  #Basic認証の場合
```

