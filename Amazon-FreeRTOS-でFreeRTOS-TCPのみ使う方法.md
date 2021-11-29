# はじめに
* Amazon FreeRTOSのリファレンス実装をそのまま使う場合mbed TLSが統合されている
* 一方で、SSL/TLS実装が不要なシステム(LAN内接続のみである場合等)や、mbed TLSの代わりに別のSSL/TLS実装体を使う場合等、FreeRTOSの上位にFreeRTOS+TCPのみを実装したくなるケースがある
* ここではこういったケースに対応するための方法を解説する

# 前提条件
* 本ページではRX65N RSKを用いた解説とする
* 基本的にボード依存のコードはスマートコンフィグレータが吸収するので「RX65N RSK」等のボード名は適宜自分が使用するボードに読み替えること
* FreeRTOS(Kernel Only)のプロジェクト作成方法は以下参考のこと
  * https://github.com/renesas/rx72n-envision-kit/wiki/%E6%96%B0%E8%A6%8F%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95%28FreeRTOS%29
* ここでは、FreeRTOS(Kernel Only)に対しFreeRTOS+TCPのみを実装し、簡易的なTCP/IP通信の動作確認を行うまでを記す

# 利用した環境
* e2 studio 2021-10
* CC-RX 3.02
* Amazon FreeRTOS 202107.00

# プロジェクト組み立て
## Etherドライバの組み込み
* FreeRTOS(Kernel Only)が組み込まれた新規プロジェクトに対し以下手順でEtherドライバの追加を行う
  * https://github.com/renesas/rx72n-envision-kit/wiki/1-Ether-TCP-IP
    * 「セクション設定変更」の項目まででOK

## FreeRTOS+TCPの組み込み
* Amazon FreeRTOS 202107.00 (commit: a038063c3b0216e0b4d46d72425388a0c2938b13) のコンポーネントであるFreeRTOS+TCPの参照先を確認
  * https://github.com/aws/amazon-freertos/tree/a038063c3b0216e0b4d46d72425388a0c2938b13/libraries/freertos_plus/standard
    * https://github.com/FreeRTOS/FreeRTOS-Plus-TCP/tree/9a25860e761036a9eb780799c9db632e3eff60c9
* git でこのコミット番号のソースコードを入手
* 新規プロジェクトの src フォルダに git で入手した FreeRTOS-Plus-TCP をコピー
  * <a href="https://github.com/renesas/amazon-freertos/wiki/data/explorer1.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/explorer1.png" width="480px" target="_blank"></a>
* FreeRTOS-Plus-TCP関連フォルダにインクルードパスを通す
  * <a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio12.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio12.png" width="480px" target="_blank"></a>
    * `${workspace_loc:/${ProjName}/src/FreeRTOS-Plus-TCP/portable/Compiler/Renesas}`
    * `${workspace_loc:/${ProjName}/src/FreeRTOS-Plus-TCP/include}`
* リソースフィルタ機能を活用し、不要なフォルダ・ファイルをフィルタしていく
  * FreeRTOS-Plus-TCP直下の *.c を使用する
  * FreeRTOS-Plus-TCP/portable
    * BufferManagement
      * BufferAllocation_1.c のみ使用する
    * Compiler
      * Renesas のみ使用する
    * NetworkInterface
      * RX のみ使用する
  * <a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio13.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio13.png" width="480px" target="_blank"></a>
* FreeRTOSIPConfig.h を以下から新規プロジェクトのfreertos_configフォルダにコピー
  * コピー元: \src\FreeRTOS-Plus-TCP\test\unit-test\ConfigFiles\FreeRTOSIPConfig.h
  * コピー先: \src\frtos_config\FreeRTOSIPConfig.h
* スマートコンフィグレータでFreeRTOSのヒープを128ブロック(128KB)確保し、コード生成する
  * <a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio15.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio15.png" width="480px" target="_blank"></a>
* Etherドライバに必要なセクション「B_ETHERNET_BUFFERS_1」の先頭番地を0x00010000から0x00800000(拡張RAM)に変更
  * <a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio16.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio16.png" width="480px" target="_blank"></a>
* この時点でビルドすると、FreeRTOS+TCPから呼び出される以下ユーザ定義関数群が未定義となる（コンパイルは通る）
  * <a href="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio14.png" target="_blank"><img src="https://github.com/renesas/amazon-freertos/wiki/data/e2_studio14.png" width="480px" target="_blank"></a>

## main_task()の実装
* 以下を参考に必要な個所を持ってくる
  * https://github.com/renesas/amazon-freertos/blob/master/vendors/renesas/boards/rx65n-rsk/aws_demos/application_code/main.c
* 未定義関数群も実装する
  * 乱数の実装は以下のXorShift method部分を持ってくる
    * https://github.com/renesas/rx-driver-package/blob/6ed52180f9c7ed9c82705d9b586fdf96b6bef8b3/source/r_t4_driver_rx/r_t4_driver_rx_vx.xx/r_t4_driver_rx/src/t4_driver.c#L569

## 以下工事中