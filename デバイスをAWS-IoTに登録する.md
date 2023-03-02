# ！注意！
以下の記事は2020年時点の情報です。
最新の設定方法は、"[デバイスをAWS-IoTに登録する](https://github.com/renesas/iot-reference-rx/wiki/デバイスをAWS-IoTに登録する)"を参照ください。

# AWSアカウントを取得する
* [AWSアカウントを取得する](https://aws.amazon.com/jp/?nc2=h_lg) -> 画面右上の「無料サインアップ」ボタンから。
	* AWS利用検討時には、AWS無料利用枠が使用可能です。
		* [AWS無料利用枠](https://aws.amazon.com/jp/free/?sc_iplace=hero-static-text-link&sc_icontent=awssm-evergreen-1st-visit-text-link&sc_icampaign=acq_aws_takeover-1st-visit&trk=ha_awssm-evergreen-1st-visit-text-link)

# AWSマネジメントコンソールにログイン
* [Amazon Web Services](https://aws.amazon.com/jp/?nc2=h_lg) -> アカウント -> AWSマネジメントコンソール

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_login.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_login.png" width="480px" target="_blank"></a>

# IoT Core のコントロールパネルに移動
* AWS のサービス -> すべてのサービス -> IoT Core

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_all_services.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_all_services.png" width="480px" target="_blank"></a>

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_iot_core.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_iot_core.png" width="480px" target="_blank"></a>

# 安全性のポリシーを作成

* 安全性 -> ポリシー -> ポリシーの作成

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy.png" width="480px" target="_blank"></a>

* 名前を入力(任意文字列) -> アドバンストモード

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy2.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy2.png" width="480px" target="_blank"></a>

* 以下コードをコピー

```
{
	"Version": "2012-10-17",
	"Statement":
	[
		{
			"Effect": "Allow",
			"Action": "iot:Connect",
			"Resource": "*"
		},
		{
			"Effect": "Allow",
			"Action": "iot:Publish",
			"Resource": "*"
		},
		{
			"Effect": "Allow",
			"Action": "iot:Subscribe",
			"Resource": "*"
		},
		{
			"Effect": "Allow",
			"Action": "iot:Receive",
			"Resource": "*"
		}
	]
}
```

* ポリシー構文 に コピー済みのコードをペースト -> 作成

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy3.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_generate_security_policy3.png" width="480px" target="_blank"></a>

# デバイス(モノ)をAWS IoTに登録する

* 管理 -> モノ -> モノの登録

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things.png" width="480px" target="_blank"></a>

* AWS IoT モノを作成する -> 単一のモノを作成する

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things2.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things2.png" width="480px" target="_blank"></a>

* Thing Registry にデバイスを追加 -> 名前(任意) -> 次へ
* 名前をテキストエディタ等にメモ(後で使用します)

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things3.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things3.png" width="480px" target="_blank"></a>

* モノに証明書を追加 -> 証明書の作成 -> **証明書/パブリックキー/プライベートキー**をダウンロード

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things4.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things4.png" width="480px" target="_blank"></a>

* **証明書/パブリックキー/プライベートキー** は必ずここでダウンロードしてください。
* **有効化ボタン** を押してください。

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things5.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things5.png" width="480px" target="_blank"></a>

* モノにポリシーを追加

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things6.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_register_things6.png" width="480px" target="_blank"></a>

# AWS IoTのエンドポイントを確認する

* エンドポイントをテキストエディタ等にメモ(後で使用します)

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_confirm_custom_endpoint.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_confirm_custom_endpoint.png" width="480px" target="_blank"></a>

# Amazon FreeRTOS をダウンロード

[Amazon FreeRTOS をダウンロード](https://github.com/renesas/amazon-freertos/wiki/Amazon-FreeRTOS%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B)

