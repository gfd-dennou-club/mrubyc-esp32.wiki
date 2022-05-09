本クラスはインスタンスを生成せず利用する

## methods

wlan.init()             # 初期化
wlan.scan()             # アクセスポイントをスキャン
wlan.isconnected?()     # ステーションが AP に繋がったかをチェック
wlan.connect('essid', 'password') # AP に接続

## 未実装
wlan = network.WLAN(network.STA_IF) # ステーションインタフェースを作成
wlan.active(True)       # インタフェースをアクティブ化


wlan.config('mac')      # インタフェースの MAC アドレスを取得
wlan.ifconfig()         # インタフェースの IP/netmask/gw/DNS アドレスを取得

ap = network.WLAN(network.AP_IF) # アクセスポイントインタフェースを作成
ap.config(essid='ESP-AP') # アクセスポイントの ESSID を設定
ap.config(max_clients=10) # ネットワークに接続できるクライアント数を設定
ap.active(True)         # インタフェースをアクティブ化



def do_connect():
    import network
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print('connecting to network...')
        wlan.connect('essid', 'password')
        while not wlan.isconnected():
            pass
    print('network config:', wlan.ifconfig())

