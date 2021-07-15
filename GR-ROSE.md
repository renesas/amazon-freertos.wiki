
# RX65N GR-ROSE
* RX65N GR-ROSE x 1台: [link](http://gadget.renesas.com/ja/product/rose.html)
* E2エミュレータLite x 1台: [link](https://www.renesas.com/jp/ja/products/software-tools/tools/emulator/e2-emulator-lite.html)
* スルーホール用テストワイヤ TTW-200(サンハヤト) x 6本: [link](https://www.sunhayato.co.jp/material2/index.php/item?id=548&cell003=%E3%83%A6%E3%83%8B%E3%83%90%E3%83%BC%E3%82%B5%E3%83%AB%E5%9F%BA%E6%9D%BF%E8%A3%BD%E5%93%81&cell004=%E5%9F%BA%E6%9D%BF%E7%94%A8%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B5%E3%83%AA%E3%83%BC&name=%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%9B%E3%83%BC%E3%83%AB%E7%94%A8%E3%83%86%E3%82%B9%E3%83%88%E3%83%AF%E3%82%A4%E3%83%A4+TTW-200)
* ICクリップ x 1本: [link](https://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=EEHD-4KRU)
* ジャンパワイヤ オス-メス × 3本: [link](https://www.switch-science.com/catalog/209/)　 (システムログを確認したい場合のみ必要)
* Pmod USBUART（Digilent) × 1個: [link](http://akizukidenshi.com/catalog/g/gM-11565/)　 (システムログを確認したい場合のみ必要)
* Windows PC x 1台
* ネットワーク接続環境
	* Ethernetの場合は、LANケーブルとインターネット接続環境
	* WiFiの場合は、アクセスポイントとインターネット接続環境
* おすすめ対象
    * Etherを使ったクラウド接続実験開始したい人
    * 小型筐体（ロボット等）に組み込むためのIoTシステムを作りたい人

# 動作確認済プロジェクト
* https://github.com/renesas/amazon-freertos/wiki/%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D%E7%8A%B6%E6%B3%81

# はんだ付け環境がある場合
* GR-ROSE CN3用コネクタ: [B4B-PH-K-S](https://www.digikey.jp/product-detail/ja/jst-sales-america-inc/B4B-PH-K-S(LF)(SN)/455-1706-ND/926613)　
* B4B-PH-K-S用ケーブル: [A04KR04KR26E51B](https://www.digikey.jp/product-detail/ja/jst-sales-america-inc/A04KR04KR26E51B/455-3147-ND/6194802)
* E2 Lite用コネクタ: [302-S141](https://www.digikey.jp/product-detail/ja/on-shore-technology-inc/302-S141/ED10522-ND/2794233)
* ユニバーサル基板:[ユニバーサル基板](https://www.amazon.co.jp/%E3%83%A6%E3%83%8B%E3%83%90%E3%83%BC%E3%82%B5%E3%83%AB-PCB%E5%9B%9E%E8%B7%AF%E5%9F%BA%E6%9D%BF-%E3%83%97%E3%83%AA%E3%83%B3%E3%83%88%E5%9F%BA%E6%9D%BF-%E5%8E%9A%E3%81%951-6mm-12%E6%9E%9A%E3%82%BB%E3%83%83%E3%83%88/dp/B072HXNQYC/ref=sr_1_12?adgrpid=51993746783&gclid=Cj0KCQjwoebsBRCHARIsAC3JP0LI33g4Ncv0hp1j97dVCswTVKgqitlVUU9uyaKfSjJ_gXSYBlot5sQaAuP2EALw_wcB&hvadid=338513872512&hvdev=c&hvlocphy=1009294&hvnetw=g&hvpos=1t1&hvqmt=e&hvrand=17746839767377687825&hvtargid=aud-761107722153%3Akwd-304627764893&hydadcr=26042_11176351&jp-ad-ap=0&keywords=%E3%83%A6%E3%83%8B%E3%83%90%E3%83%BC%E3%82%B5%E3%83%AB%E5%9F%BA%E6%9D%BF&qid=1570358293&sr=8-12)

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/gr-rose_with_solder.jpg" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/gr-rose_with_solder.jpg" width="480px" target="_blank"></a>

# 推奨ソフトウェア環境 (e2 studio/gcc)
* IDE: e2 studio: [link](https://www.renesas.com/jp/ja/products/software-tools/tools/ide/e2studio.html)
* Compiler: GCC for Renesas x.x.x.xxxxxx-GNURX: [link](https://gcc-renesas.com/ja/)

# GR-ROSEとE2エミュレータLite接続方法
GR-ROSEのCN3(4pin)にE2エミュレータLite(またはE1エミュレータ)用の接続端子が配線されています。
E2エミュレータLiteの14ピンコネクタにスルーホール用テストワイヤを差し込み、もう一方をGR-ROSEのCN3に差し込みます。
E2エミュレータLiteの14ピンコネクタ側のGND端子は3本あり、1本はGR-ROSEのCN3のGND、2本はICクリップで束ね、GR-ROSEのCN1のGNDに接続します。

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/gr-rose_with_e2lite.jpg" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/gr-rose_with_e2lite.jpg" width="480px" target="_blank"></a>

## GR-ROSE CN3 拡大図(赤枠が1pin)

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/gr-rose_cn3.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/gr-rose_cn3.png" width="480px" target="_blank"></a>

## E2 Emulator Lite 14pin connector 1pin インジケータ 拡大図

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2lite_1pin.jpg" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2lite_1pin.jpg" width="480px" target="_blank"></a>

## E2 Emulator Lite 14pin connector 配線拡大図 (赤枠が1pin)

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2lite_connection.jpg" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2lite_connection.jpg" width="480px" target="_blank"></a>

## E2 Emulator Lite 14pin connector ピン配置

|1|3|5|7|9|11|13|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|2|4|6|8|10|12|14|

## GR-ROSE / E2 Emulator Lite 14pin connector 配線表

    GR-ROSE CN3    ----- E2 Emulator Lite 14pin connector
    pin1(VCC)      ----- pin8
    pin2(GND)      ----- pin2, pin12, pin14
    pin3(MD)       ----- pin7
    pin4(#RES)     ----- pin13

# GR-ROSEとPmod USBUART接続方法 (システムログを確認したい場合のみ必要)

## GR-ROSE(CN4) - Pmod USBUART 配線拡大図 (赤枠が1pin)

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/gr-rose_cn4.jpg" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/gr-rose_cn4.jpg" width="480px" target="_blank"></a>

## GR-ROSE(CN4) ピン配置

|6|5|4|3|2|1|
|:---:|:---:|:---:|:---:|:---:|:---:|
|12|11|10|9|8|7|

## Pmod USBUART ピン配置

|6|5|4|3|2|1|
|:---:|:---:|:---:|:---:|:---:|:---:|

## GR-ROSE(CN4) / Pmod USBUART 配線表

    GR-ROSE CN4    ----- Pmod USBUART
    pin6(VCC)      ----- pin6
    pin5(GND)      ----- pin5
    pin10(TxD)     ----- pin2
    pin9(RxD)      ----- pin3 <基本不要。マイコン側でのUART受信を使用する場合は接続する>
