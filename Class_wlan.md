## methods

### ステーションインタフェースを作成
#### wlan = WLAN.new('STA') 

### インタフェースをアクティブ化
#### wlan.active(True)       

### アクセスポイントをスキャン
#### wlan.scan()             

### ステーションが AP に繋がったかをチェック
#### wlan.is_connected?     

### AP に接続
#### wlan.connect('essid', 'password')

### インタフェースの IP/netmask/gw/DNS アドレスを取得 
#### wlan.ifconfig()     

### インタフェースの IP アドレスを取得
#### wlan.config('ip')

### インタフェースの MAC アドレスを取得      
#### wlan.config('mac')       
    
### 実行
#### invoke( url )
* url : URL of a Web page

```ruby
wlan.invoke( "http://www.gfd-dennou.org/" )
```

## 注意
現在はステーションインターフェイス (STA_IF, 端末) のみサポート．
アクセスポイントインターフェイス (AP_IF) はサポートしていない．