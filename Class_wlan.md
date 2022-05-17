# WLAN

## Constructor
### wlan = WLAN.new( mode, flag ) 

+ mode : STA or AP (現在は STA のみサポート)
+ flag : インターフェイスのアクティブ化 (true or false)

例
```ruby
wlan = WLAN.new( mode, WLAN::ACTIVE )   
```

## インタフェースをアクティブ化
### wlan.active( flag )
+ flag : True

```ruby
wlan = WLAN.new( mode ) 
wlan.active(True)
```

## アクセスポイントをスキャン
### wlan.scan()             

```ruby
wlan.scan()   
```
## ステーションが AP に繋がったかをチェック
### wlan.is_connected?   
```ruby
wlan.is_connected?     
```
## AP に接続
### wlan.connect(essid, password)
+ essid : アクセスポイントの ESSID
+ password : アクセスポイントのパスワード
```ruby
wlan.connect('essid', 'password')
```

## インタフェースの IP/netmask/gw/DNS アドレスを取得 
### wlan.ifconfig()     

```ruby
wlan.ifconfig()    
```
## インタフェースの情報取得
#### wlan.config( parm )
+ parm : パラメタ

例: IP アドレスを取得
```ruby
wlan.config('ip')     
```
例: インタフェースの MAC アドレスを取得   
```ruby
wlan.config('mac')       
```

## 実行
### invoke( url ), access( url )
* url : URL of a Web page

```ruby
wlan.invoke( "http://www.gfd-dennou.org/" )
wlan.access( "http://www.gfd-dennou.org/" )
```

## 注意
現在はステーションインターフェイス (STA_IF, 端末) のみサポート．
アクセスポイントインターフェイス (AP_IF) はサポートしていない．