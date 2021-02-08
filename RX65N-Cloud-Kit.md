# RX65N Cloud Kitのハードウェア環境
## 準備するもの
1. RX65N Cloud Kit + WiFiモジュール
1. インターネット接続可能なルータ
1. Windows PC (RX MCUsの開発環境一式が入っていること(e2 studio/CC-RX/Renesas Flash Programmer))
1. Wifi ルータ

## 接続方法
```
RX65N Cloud Kit ---+---WiFiモジュール---インターネット接続可能なルータ
 |(*)              |
PC-----------------+

(*)RX65N Cloud KitとPCは別途以下2接続が成されていること。
・RX65N Cloud Kitコネクタ-----PC(USB)
```

# RX65N Cloud Kit用認証対象ファームウェア
* gitでRXマイコン用のAmazon FreeRTOSリポジトリをクローンする: https://github.com/renesas/amazon-freertos
    * 動作確認済みのコミット: https://github.com/renesas/amazon-freertos/commit/cac97abb98758bb8388259a0d7305899d1a80d58 (branch: 202002.00_IDT)
        * test result log: 更新中
* gitでAmazon FreeRTOS Toolsリポジトリをクローンする: https://github.com/renesas/Amazon-FreeRTOS-Tools
    * 動作確認済みのコミット: https://github.com/renesas/Amazon-FreeRTOS-Tools/commit/2d645e666706d1320e436193f8b3e685dda7ca84