## ESP32セットアップ
* ArduinoIDEセットアップ
    * 参考サイト：https://interface.cqpub.co.jp/esp32-arduino-ide-2/
    * 作者はArduinoIDE 1.8.19を使用
* ソースコードをダウンロード
  * https://github.com/rsna6ce/OLIXIE
  * git cloneする
  * または、ZIPダウンロードしてから展開する  
**※展開したフォルダ名`OLIXIE-main`を`OLIXIE`に変更すること**  
![image](https://github.com/rsna6ce/OLIXIE/assets/86136223/9feb46de-ee79-4446-8a5b-178d4b3ac58d)
* OLIXIE.ino を Arduino IDEで開く
* ESP32とWindowsPCをMicroUSBケーブルで接続
* ボード設定
    * Aideepen ESP32 DOIT ESP32 DEVKIT V1互換の場合  
![image](https://github.com/rsna6ce/OLIXIE/assets/86136223/11765613-3c59-4897-af7f-c1283024242f)
    * COMポート番号は環境に合わせて設定する
* ツール＞ライブラリマネージャから必要なライブラリをインストールする
    * Adafruit SSD1306 (Ver.2.5.7)
    * Adafruit GFX Library (Ver.1.11.3)
    * ライブラリは検索欄にSSD1306やGFXなどのキーワードを入力して検索すると探しやすい
    * バージョンは作者が動作確認時のバージョンであり、それより新しいものであれば原則大丈夫。  
（もしビルドエラーが出たり、期待する動作をしない場合はバージョンを合わせると良い）
* 必要に応じてプログラムを修正する
* ツールメニューからシリアルモニタを起動しておく
  * LFのみ 115200bps
* スケッチメニューからマイコンボードに書き込む
  * aideepenのESP32以外のボードを使うときは、BOOTボタンを押しながらENボタンを押して、書き込みが始まるまでBOOTボタンを押し続ける
  * aideepenのESP32は押さなくてもOK
* 最後のメッセージがこのようになればOK
  ```
  ...
  Writing at 0x000c8d0a... (100 %)
  Wrote 761408 bytes (494502 compressed) at 0x00010000 in 7.8 seconds (effective 777.2 kbit/s)...
  Hash of data verified.
  
  Leaving...
  Hard resetting via RTS pin...
  ```