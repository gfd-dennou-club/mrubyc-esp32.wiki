## methods

```
wlan = WLAN.new('STA')  # ステーションインタフェースを作成
wlan.active(True)       # インタフェースをアクティブ化
wlan.scan()             # アクセスポイントをスキャン
wlan.is_connected?      # ステーションが AP に繋がったかをチェック
wlan.connect('essid', 'password') # AP に接続
wlan.config('mac')      # インタフェースの MAC アドレスを取得
wlan.config('ip')       # インタフェースの MAC アドレスを取得
wlan.ifconfig()         # インタフェースの IP/netmask/gw/DNS アドレスを取得
```

## 注意
現在はステーションインターフェイス (STA_IF, 端末) のみサポート．
アクセスポイントインターフェイス (AP_IF) はサポートしていない．