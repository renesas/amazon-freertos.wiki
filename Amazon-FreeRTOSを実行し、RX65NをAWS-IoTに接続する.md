# ！注意！
以下の記事は2020年時点の情報です。
最新の設定方法は、"[Amazon FreeRTOSを実行し、RXデバイスをAWS IoTに接続する](https://github.com/renesas/iot-reference-rx/wiki/FreeRTOSプログラムを実行し、AWS-IoTに接続する)"を参照ください。

# IoT Core コントロールパネルで RX65N からのメッセージを待ち受ける設定を行う

* IoT Core コントロールパネルで トピックへのサブスクライブを行う
	* [IoT Core のコントロールパネルに移動](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B#iot-core-%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%AB%E3%83%91%E3%83%8D%E3%83%AB%E3%81%AB%E7%A7%BB%E5%8B%95)
	* テスト -> トピックへサブスクライブする -> トピックのサブスクリプションに「#」を指定(ワイルドカード) -> トピックへのサブスクライブボタン

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug7.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug7.png" width="480px" target="_blank"></a>

# デバッグログを表示する
* Amazon FreeRTOSはデバッグログを常に出力している
* RX65N RSKにおける出力先は、G1CUSB0 である
* USBケーブルでG1CUSB0 コネクタと、PC のUSBポートを接続しPC上で以下設定でTeratermのシリアルポートを開いておく
    * ボーレート：115200 bps
    * データ：8 bit
    * パリティ：none
    * ストップ：1 bit
    * フロー制御：none

# RX65NにAmazon FreeRTOSをダウンロード

* e2 studio 画面左上の 虫 アイコンを押す

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug.png" width="480px" target="_blank"></a>

* パースペクティブの切り替えの確認は「はい」を選択

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug2.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug2.png" width="480px" target="_blank"></a>

* _PowerOn_Reset の下側に緑色の帯(プログラムカウンタの現在位置)が表示されることを確認

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug3.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug3.png" width="480px" target="_blank"></a>

# RX65NでAmazon FreeRTOSを実行

* Restart ボタンを押す

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug4.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug4.png" width="480px" target="_blank"></a>

* main() にブレークすることを確認

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug5.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug5.png" width="480px" target="_blank"></a>

* 再開 ボタンを押す

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug6.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug6.png" width="480px" target="_blank"></a>

# IoT Core コントロールパネル で RX65N からの Hello World メッセージを確認する

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug8.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio_debug8.png" width="480px" target="_blank"></a>

