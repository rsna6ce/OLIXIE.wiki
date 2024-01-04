# 使い方
## Wifi接続先の初回設定
* Wifiルーターの近くで作業を行う
* USBケーブルをUSB電源につなぐ
* 🙂OLIXIE🙂表示 ->
* -> Wifi...表示 -> 
* WPS...表示となったら、WifiルーターのWPSボタンを押す
* SUCCESS. ->
* RESTART. ->
* 再起動後、時刻が表示されたらOK
* Wifi接続設定完了したら設定は保存される
## 注意
* USBケーブルは、強く押し込んだり引っ張ったりねじったりしないでください
    * USBケーブルを接続している基板は簡易に固定されているだけなので、基板が外れて内部配線が断線する場合があります
* 出来るだけ出力の安定したUSB電源を使用してください
    * 100円ショップなどの5V 1A電源で粗悪なものは、起動時に電力不足で不安定になる場合があります
    * 長いUSB延長ケーブルでも電圧降下で不安定になる場合があります
    * 不安定な動作：電源起動後、OLIXIEロゴ表示とWIFI...表示を繰り返すリセットループになります  
（Wifi起動の瞬間の電力不足）
## USBシリアル接続によるWifi接続先設定
* WPS機能の無いWifiルーターを使用している場合や、相性問題でWPS接続が使用できない場合は、こちらの方法を使用する
* Windowsのパソコンが必要
* USBシリアルドライバのインストール （USBケーブルを接続して自動認識しない場合）
    * こちらの記事を参考にCP210xドライバをインストールする
    * https://labo.mycabin.net/electronics-programming/arduino-esp32/361/
* シリアル接続できるターミナルソフトを用意する
    * 例）
    * ArduinoIDE シリアルモニタ
    * mobaXterm (オススメフリーソフト)
        * https://mobaxterm.mobatek.net/download.html
    * 接続設定
        * Speed bps: 115200
        * Data bit: 8
        * Stop bits: 1
        * Flow control: none
* 以下、mobaXtermの操作例
    * ターミナルをCOMポートに接続する（Silicon Labs CP210x...という名前）
    * `To specify the SSID, press the y key within 3 seconds.`  
というメッセージが表示されたら、すぐ y Enterキーを押す
    * `input SSID and press Enter.`  
というメッセージが表示されたら、SSIDをキーボードで入力してEnterキーを押す
        * 入力途中の文字は表示されないが後で確認出来る
        * SSIDは、2.4GHz帯のSSIDを設定すること。ESP32の仕様で5GHz帯のSSIDには接続出来ない
    * `input password and press Enter.`  
というメッセージが表示されたら、パスワードを入力してEnterキーを押す
    * 入力した文字が表示される。設定が合っていれば yes をそうでなければ no を入力してEnterキーを押す
    ```
    SSID: (入力したSSID）
    pass: （入力したパスワード）
    OK? input yes or no and Enter key.
    ````
    * 接続成功を確認する
    ```
    WiFi.begin
    .
    .
    Connected to （入力したSSID）
    IP address: （割り当てられたIPアドレス）
    configTime
    Thursday, January 04 2024 14:27:50
    ```
    * OLEDパネルに時刻が表示されたらOK、Wifi接続設定は保存される