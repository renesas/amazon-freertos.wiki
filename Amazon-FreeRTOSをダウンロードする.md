# はじめに

* RX MCUs Amazon FreeRTOS には以下3種類のダウンロード方法があります
1. [Amazon Web Services](https://github.com/renesas/amazon-freertos/wiki/Amazon-FreeRTOS%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B#amazon-web-services%E3%81%8B%E3%82%89%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B) からダウンロードする
1. [GitHub(aws)](https://github.com/renesas/amazon-freertos/wiki/Amazon-FreeRTOS%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B#githubaws%E3%81%8B%E3%82%89%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B) からダウンロードする
1. [GitHub(renesas)](https://github.com/renesas/amazon-freertos/wiki/Amazon-FreeRTOS%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B#githubrenesas%E3%81%8B%E3%82%89%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%99%E3%82%8B) からダウンロードする

	* Amazon FreeRTOS Qualification Programによる検証をパスした環境をそのまま使用したい場合は、1 からダウンロードしてください。（推奨）
	* 最新版のAmazon FreeRTOSを使用する場合は、2 からダウンロードしてください。
	* GR-ROSE 等で実験する場合は、3 からダウンロードしてください。

--

1. はAmazon FreeRTOS Qualification Programによる検証に合格したパッケージがダウンロードできます。ただし、最新版のコードや、検証に使用したRXマイコンボード以外のパッケージは含まれません。
1. は最新版のコードが含まれます。検証に使用したRXマイコンボード以外のパッケージは含まれません。
1. は最新版のコードは含まれません。検証に使用したRXマイコンボード以外のパッケージが含まれます。

|No|Amazon FreeRTOS Qualification Programによる検証|最新版|検証に使用したRXマイコンボード以外のパッケージ|
|:-:|:-:|:-:|:-:|
|1|〇|×|×|
|2|×|〇|×|
|3|×|×|〇|

# Amazon Web Servicesからダウンロードする

* [AWSマネジメントコンソールにログイン](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B#aws%E3%83%9E%E3%83%8D%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB%E3%81%AB%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3-1)

* [IoT Core のコントロールパネルに移動](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B#iot-core-%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%AB%E3%83%91%E3%83%8D%E3%83%AB%E3%81%AB%E7%A7%BB%E5%8B%95)

* IoT Core のコントロールパネル -> ソフトウェア -> ダウンロードの設定

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_amazon_freertos_download.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_amazon_freertos_download.png" width="480px" target="_blank"></a>

* Amazon FreeRTOS デバイスソフトウェア
	* ブラウザ上で様々なコンフィグレーションが可能です
	* コンフィグレーションに応じた最小構成のプロジェクトを自動生成可能です

<a href="https://github.com/renesas/amazon-freertos/wiki/data/aws_amazon_freertos_download2.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/aws_amazon_freertos_download2.png" width="480px" target="_blank"></a>

# GitHub(aws)からダウンロードする

[Amazon FreeRTOS](https://github.com/aws/amazon-freertos) -> [release build](https://github.com/aws/amazon-freertos/releases) -> 最新版

<a href="https://github.com/renesas/amazon-freertos/wiki/data/github_download2.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/github_download2.png" width="480px" target="_blank"></a>

* git リポジトリからクローンすることも可能です。
	* https://github.com/aws/amazon-freertos.git

# GitHub(renesas)からダウンロードする

[Renesas MCUs Amazon FreeRTOS](https://github.com/renesas/amazon-freertos) -> [release build](https://github.com/renesas/amazon-freertos/releases) -> 最新版

<a href="https://github.com/renesas/amazon-freertos/wiki/data/github_download.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/github_download.png" width="480px" target="_blank"></a>

* git リポジトリからクローンすることも可能です。
	* https://github.com/renesas/amazon-freertos.git

# Amazon FreeRTOSを設定する
[Amazon FreeRTOSを設定する](https://github.com/renesas/amazon-freertos/wiki/Amazon-FreeRTOS%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)
