# はじめに
* Renesas MCUs Amazon FreeRTOS は様々な環境に対応しています
* 本項では、e2 studio/GCC/GR-ROSE の環境を例に説明します
* 図中や説明中にある環境特有の言葉はご利用の環境の言葉に適宜読み替えてください

# ベースフォルダの定義
* ダウンロード後解凍またはgitでクローンした Amazon FreeRTOS のルートフォルダを ${base_folder} と表記します
* ${base_folder} には demos や lib や tests フォルダが存在します
* ベースフォルダは、Cドライブ直下等浅いパスにしてください。パス全長が256文字を超えるとe2 studioはビルド時にエラーを出力します。

# e2 studio 起動 / プロジェクトインポート
* e2 studio のアイコンをダブルクリックして起動

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio.png" width="480px" target="_blank"></a>

* ワークスペースを指定

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio2.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio2.png" width="480px" target="_blank"></a>

* e2 studio起動確認

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio3.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio3.png" width="480px" target="_blank"></a>

* プロジェクトインポート

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio4.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio4.png" width="480px" target="_blank"></a>

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio5.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio5.png" width="480px" target="_blank"></a>

* 参照ボタンで ${base_folder}\demos\renesas\rx65n-gr-rose\gnurx-e2studio を指定
	* ただしくインポートできると、「プロジェクト」にインポートしたプロジェクトが表示される

* 無線LANを使用する場合は、${base_folder}\demos\renesas\rx65n-gr-rose-uart-esp8266/gnurx-e2studio/ を指定

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio6.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio6.png" width="480px" target="_blank"></a>

* 復元ボタンを押す

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio7.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio7.png" width="480px" target="_blank"></a>

* プロジェクト -> すべてをビルド -> 0 errors を確認

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio8.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio8.png" width="480px" target="_blank"></a>

* プロジェクトエクスプローラ -> aws_demos -> application_code -> common_demos -> include -> aws_credential.h

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio9.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio9.png" width="480px" target="_blank"></a>

* 以下2種(WIFI利用の場合4種)マクロに設定を施します。 " " の中身を置き換える
	* clientcredentialMQTT_BROKER_ENDPOINT -> [AWS IoTのエンドポイントを確認する](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B#aws-iot%E3%81%AE%E3%82%A8%E3%83%B3%E3%83%89%E3%83%9D%E3%82%A4%E3%83%B3%E3%83%88%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B) で確認した エンドポイント の名前
	* clientcredentialIOT_THING_NAME -> [デバイスをAWS IoTに登録する](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B#%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%83%A2%E3%83%8E%E3%82%92aws-iot%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B) で登録した モノ の名前
	* clientcredentialWIFI_SSID (WIFI利用の場合) -> 接続するアクセスポンとのSSID
	* clientcredentialWIFI_PASSWORD (WIFI利用の場合) -> 接続するアクセスポイントのパスワード

# モノの証明書、プライベートキーの取り込み

* [デバイスをAWS IoTに登録する](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B#%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%83%A2%E3%83%8E%E3%82%92aws-iot%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B) で生成したモノの証明書、プライベートキーをソースコードに取り込み
* ${base_folder}\tools\certificate_configuration\CertificateConfigurator.html を起動
* [デバイスをAWS IoTに登録する](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B#%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%83%A2%E3%83%8E%E3%82%92aws-iot%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B) で生成したモノの証明書、プライベートキーの以下2ファイルをCertificateConfigurator.htmlに指定
	* xxxxxxxxxx-certificate.pem.crt
	* xxxxxxxxxx-private.pem.key
* Generate and save aws_clientcredential_key.h ボタンを押す
* 生成された aws_clientcredential_key.h を ${base_folder}\demos\common\include\aws_clientcredential_key.h に上書き

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio10.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio10.png" width="480px" target="_blank"></a>

* プロジェクト -> すべてをビルド -> 0 errors を確認

<a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio8.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio8.png" width="480px" target="_blank"></a>

# セキュリティに関する Amazon からの重要なメッセージ
* 「モノの証明書」と「プライベートキー(秘密鍵)」は、AWS接続のための「アカウント名」「パスワード」に相当するデータです
* これらは厳重に管理されるべきです
* Amazon FreeRTOS の[ソースコード](https://github.com/aws/amazon-freertos/blob/master/demos/common/include/aws_clientcredential_keys.h)にも以下のように記されています
```
/* The constants above are set to const char * pointers defined in aws_dev_mode_key_provisioning.c,
 * and externed here for use in C files.  NOTE!  THIS IS DONE FOR CONVENIENCE
 * DURING AN EVALUATION PHASE AND IS NOT GOOD PRACTICE FOR PRODUCTION SYSTEMS 
 * WHICH MUST STORE KEYS SECURELY. */
```
* このセキュリティリスクは [モノの証明書に紐づく秘密鍵等の重要データをTrusted Secure IPで秘匿する方法](https://github.com/renesas/amazon-freertos/wiki/%E3%83%A2%E3%83%8E%E3%81%AE%E8%A8%BC%E6%98%8E%E6%9B%B8%E3%81%AB%E7%B4%90%E3%81%A5%E3%81%8F%E7%A7%98%E5%AF%86%E9%8D%B5%E7%AD%89%E3%81%AE%E9%87%8D%E8%A6%81%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92Trusted-Secure-IP%E3%81%A7%E7%A7%98%E5%8C%BF%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95) で対策可能です
* GR-ROSEに搭載されているRX65Nは[Trusted Secure IP](https://www.renesas.com/jp/ja/about/press-center/news/2017/news20171113.html)というセキュリティIP内蔵品です
* 輸出規制該当品のため需要者特定が必要ですが、[ルネサス技術お問い合わせ窓口](https://www.renesas.com/jp/ja/support/contact.html)に問い合わせることで[Trusted Secure IPドライバ](https://www.renesas.com/jp/ja/products/software-tools/software-os-middleware-driver/security-crypto/trusted-secure-ip-driver.html)を提供可能です
* また、Amazon FreeRTOS内蔵の mbed TLS の Trusted Secure IP対応カスタム版(開発中) も合わせて提供可能です
* RX65N@120MHz Trusted Secure IPでSSL/TLSのTLS_RSA_WITH_AES_128_CBC_SHAをアクセラレートし 40Mbps 程度の性能を確認(詳細評価中)しております

# Amazon FreeRTOSを実行し、RX65NをAWS IoTに接続する
[Amazon FreeRTOSを実行し、RX65NをAWS IoTに接続する](https://github.com/renesas/amazon-freertos/wiki/Amazon-FreeRTOS%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%97%E3%80%81RX65N%E3%82%92AWS-IoT%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B)
