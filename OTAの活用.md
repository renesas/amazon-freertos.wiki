# はじめに

* 本稿ではAmazon FreeRTOSのOTA機能を活用するために必要な情報をまとめます。
* 以降説明では「ですます調」でなくなります。
* 本稿を清書したドキュメントをルネサスウェブサイトに公開しました。
  * https://www.renesas.com/document/apn/renesas-mcu-firmware-update-design-policy

# メモを書いている人
*  https://github.com/HirokiIshiguro

# ブートローダの構築
## ブートローダとは？
* システム起動時に以下機能を提供するもの
    1. システムのファームウェアが破損していないかをチェックする機構
    1. システムのファームウェアが破損していた場合それを自動的に復旧する機構
    1. システムのファームウェアが正しい状態であることを確認し、選択的にシステムのファームウェアをロードし起動する機構

* Amazon FreeRTOS Qualification Developer Guideにブートローダが備えるべき要件がまとめられている
    * [Amazon FreeRTOS Qualification Developer Guide Bootloader要件](https://github.com/renesas-rx/amazon-freertos/blob/master/tests/Amazon%20FreeRTOS%20Qualification%20Developer%20Guide.pdf)
        * Appendix J: Bootloader 参照
        * 2020/04/17現在この項目は新しいものに進化している。追従について要検討。

## ブートローダに求められる要件(Amazon FreeRTOS Qualification Developer Guideより)
1. The bootloader shall be stored in non-volatile memory so it cannot be overwritten.
1. The bootloader shall verify the cryptographic signature of the downloaded application image. Signature verification must be consistent with the OTA image signer. See Appendix I: OTA Updates for supported signatures.
1. The bootloader shall not allow rolling back to a previously installed application image.
1. The bootloader shall maintain at least one image that can be booted.
1. If the MCU contains more than one image then the image that is executed shall be the latest (newest). The newest version can be determined based on implementation, for example a user defined sequence number, application version etc. As per other requirements, this can only be the case until a newer version has been verified and proven functional.
1. If the MCU cannot verify any images then it shall place itself into a controlled benign state. In this state it prevents itself from being taken over by ensuring no actions are performed.
1. These requirements shall not be breached even in the presence of an accidental or malicious write to any MCU memory location (key store, program memory, RAM, etc.)
1. The bootloader shall support self-test of a new OTA image. If test execution fails, the bootloader shall roll back to the previous valid image. If test execution succeeds, the image shall be marked valid and the previous version erased.

## 要約
1. ブートローダは不揮発性メモリに格納され、上書きできてはいけない
1. ブートローダはダウンロードしたアプリケーションイメージに対して電子署名を用いて検証しなければならない。電子署名はOTA image signerと互換である必要がある。詳しくはAppendix I: OTA Updatesを参照。
1. ブートローダは直前にインストールされていたアプリケーションにロールバックできてはいけない
1. ブートローダは少なくとも1個のイメージでブートできるようシステムを維持できなければならない
1. もしMCUが1個以上のイメージを持つ場合、起動できるイメージは最新のものでなければならない。バージョン選択は実装依存であり、それはたとえばユーザ定義のシーケンス番号であったりアプリバージョンであったりする。ただし、バージョン選択できるのは、最新のイメージが確定するまでの間である。
1. もしMCUがイメージの検証に失敗する場合であっても正しく制御された"検証が失敗した"状態を維持できなければならない。この状態においては何ら有効な動作が行われない状態となり、そこから遷移できてしまってはいけない。
1. これらの要件は事故や悪意のあるコードなどによる不正ROM書き換えによって妨げられてはならない。
1. ブートローダは新しいOTAイメージに対しセルフテストを行えなければならない。このセルフテストが失敗するならば、ブートローダは直前の正常なイメージにロールバックできなければならない。もしセルフテストに成功するならば、ブートローダは直前の正常なイメージを削除し、新しいOTAイメージを正常なイメージと認識するようマークすることができる。

## RX65Nでの実装方針(要件との照らし合わせ)
1. ブートローダは不揮発性メモリに格納され、上書きできてはいけない
    * 不揮発性メモリに格納される：OK
    * 上書きできてはいけない：OK。
        * 0xFFEC0000-0xFFFFFFFF を Flash Access Window(FAW) でセルフプログラミング禁止にしておけば良い
        * さらに、FAW レジスタの書き換えを禁止する、FSPR (アクセスウィンドウプロテクトビット)をセットすれば buffer 以外が書き換え禁止になる。
        * この設定を行うと、そのチップはブランク状態に戻せなくなるので要注意

```
 +----------------------+----------------------+ 0xFFE00000+--------+---------------+
 |                      |  buffer              | <768KB>   |        | not protected |
 |  temporary area      +----------------------+ 0xFFEC0000| bank1  +---------------+
 |                      |  Bootloader(mirror)  | <256KB>   |        |               |
 +----------------------+----------------------+ 0xFFF00000+--------+               |
 |                      |  user program        | <768KB>   |        | protected     |
 |  execute area        +----------------------+ 0xFFFC0000| bank0  |               |
 |                      |  Bootloader          | <256KB>   |        |               |
 +----------------------+----------------------+ 0xFFFFFFFF+--------+ --------------+ <- reset vector
```

2. ブートローダはダウンロードしたアプリケーションイメージに対して電子署名を用いて検証しなければならない。電子署名はOTA image signerと互換である必要がある。詳しくはAppendix I: OTA Updatesを参照。
    * ブートローダはダウンロードしたアプリケーションイメージに対して電子署名を用いて検証しなければならない: OK。以下2ケースを想定。
        * case1: Amazon Web Services を使用する際はOTA image signer互換 (ECDSA + SHA256)
        * case2: Amazon Web Services を使用しない場合は独自形式 (SHA256)
            * ファームウェアの暗号化について追って実装する必要あり。
1. ブートローダは直前にインストールされていたアプリケーションにロールバックできてはいけない
    * ブートローダは直前にインストールされていたアプリケーションにロールバックできてはいけない: OK
1. ブートローダは少なくとも1個のイメージでブートできるようシステムを維持できなければならない
    * ブートローダは少なくとも1個のイメージでブートできるようシステムを維持できなければならない: OK
1. もしMCUが1個以上のイメージを持つ場合、起動できるイメージは最新のものでなければならない。バージョン選択は実装依存であり、それはたとえばユーザ定義のシーケンス番号であったりアプリバージョンであったりする。ただし、バージョン選択できるのは、最新のイメージが確定するまでの間である。
    * もしMCUが1個以上のイメージを持つ場合、起動できるイメージは最新のものでなければならない: OK 
    * バージョン選択は実装依存であり、それはたとえばユーザ定義のシーケンス番号であったりアプリバージョンであったりする。ただし、バージョン選択できるのは、最新のイメージが確定するまでの間である。: OK
        * 1個しかイメージが入らない。選択式になってないため、常に最新のものが起動される。将来ダウンロードデータフォーマットのSequence Numberを活用し、1個前のイメージのSequence Numberより大きなSequence Numberを持つイメージでないと、受け付けないように改良する見込み。このときSequence Numberはより強固に守るため、セキュリティIPと連動すると尚良い。現状はそこまで市場要求が高まってないと思われるため、フレームだけ用意して未実装とする。
1. もしMCUがイメージの検証に失敗する場合、検証に成功するイメージを選択する状態に戻らなければならない。イメージの検証に失敗する状態が継続されてはならない。
    * もしMCUがイメージの検証に失敗する場合、検証に成功するイメージを選択する状態に戻らなければならない: OK
    * イメージの検証に失敗する状態が継続されてはならない: OK
1. これらの要件は事故や悪意のあるコードなどによる不正ROM書き換えによって妨げられてはならない。
    * これらの要件は事故や悪意のあるコードなどによる不正ROM書き換えによって妨げられてはならない: OK
1. ブートローダは新しいOTAイメージに対しセルフテストを行えなければならない。このセルフテストが失敗するならば、ブートローダは直前の正常なイメージにロールバックできなければならない。もしセルフテストに成功するならば、ブートローダは直前の正常なイメージを削除し、新しいOTAイメージを正常なイメージと認識するようマークすることができる。
    * ブートローダは新しいOTAイメージに対しセルフテストを行えなければならない: OK
    * このセルフテストが失敗するならば、ブートローダは直前の正常なイメージにロールバックできなければならない: OK
    * もしセルフテストに成功するならば、ブートローダは直前の正常なイメージを削除し、新しいOTAイメージを正常なイメージと認識するようマークすることができる: **<<セルフリセットが2回必要なので敢えてのNG：今後Amazonと議論したい>>**
        * また、「セルフテストが失敗するならば、ブートローダは直前の正常なイメージにロールバックできなければならない」という項目と「セルフテストを行うためには新しいイメージを起動し実際にネットワーク通信を試みてみる必要がある」事実が相反しており矛盾しているようにも思える
    * セルフテストでOTA動作を確認しないと、ファームウェアの更新はできたがOTA機能が正しく動かない＝以降アップデート不可、という状態を作り込んでしまう可能性がある。従って、ブートローダはTESTING状態を確認した後、いったんユーザアプリに制御を渡し、ユーザアプリ側のAmazon FreeRTOS OTAライブラリ内のOTA Taskによってセルフテストが実行され、そこでOKになったらようやく状態がVALIDになる恰好となる。
    * **通しの状態遷移は以下の通り <<Amazonの言う通り実装した場合(仮の実装の話)>>**
        * VALID状態でOTA動作、新ファームウェアのライフサイクルはTESTING、この状態で **<<セルフリセット=1回目>>** しブートローダに制御を渡す
        * TESTING状態でファームウェア正当性確認を行い、問題なければTESTING状態のまま、ユーザアプリに制御を渡す
        * TESTING状態でユーザアプリはAmazon FreeRTOS OTAライブラリを起動するとOTAライブラリがセルフテストを行い成功すればTESTING2状態に変更し **<<セルフリセット=2回目>>** を行う
        * ブートローダはTESTING2状態でファームウェア正当性確認を行い、問題なければVALID状態に変更し、旧ファームウェアを削除し、ユーザアプリに制御を渡す(最初に戻る)
            * この動作は実現は可能と思われるが、システム上最適な動作かというとセルフリセットが2回も発生し疑問が残るため、以下<<Renesas実装(実際の実装の話)>>での実装とした
    * **通しの状態遷移は以下の通り <<Renesas実装(実際の実装の話)>>**
        * VALID状態でOTA動作、新ファームウェアのライフサイクルはTESTING、この状態で **<<セルフリセット=1回目>>** しブートローダに制御を渡す
        * TESTING状態でファームウェア正当性確認を行い、問題なければVALIDに変更し、旧ファームウェアを削除し、ユーザアプリに制御を渡す
        * VALID状態でユーザアプリはAmazon FreeRTOS OTAライブラリを起動するとOTAライブラリがセルフテストを行い成功すればそのままシステム稼働する（然るべき手段でユーザがシステムリセットする。正しく電源OFFするとか)
    * **通しの状態遷移は以下の通り <<Amazonの言う通り実装した場合(仮の実装の話)->Amazonにさらにアドバイスを貰った方式の場合(2020/08/21認識すり合わせ済)>>**
        * VALID状態でOTA動作、新ファームウェアのライフサイクルはTESTING、この状態で **<<セルフリセット=1回目>>** しブートローダに制御を渡す
        * TESTING状態でファームウェア正当性確認を行い、問題なければTESTING状態のまま、ユーザアプリに制御を渡す
            * このときブートローダはTESTING状態でユーザアプリを呼び出す場合、ユーザアプリでセルフテストが完了すると考えられる期待値(2分等)を保持したウォッチドッグタイマ(に相当するソフトウェアタイマ＆ソフトウェアリセットでも可能と考える)を起動しておく
                * ウォッチドッグタイマの値はユーザアプリの作りにより変動するため、ユーザアプリのヘッダ領域0x000-0x2ffのどこかにMAX_SELFTEST_TIMEといったフィールドを用意しブートローダはそれを参照する
                * またユーザアプリのヘッダ領域0x000-0x2ffのどこかにSELFTEST_FLAGを用意し、NOT_STARTED(アップデータ配信時の初期状態)、STARTED、OK、FAILをパラメータとして用意しておき、ウォッチドッグタイマ開始時にSTARTEDに変更する
        * TESTING状態でユーザアプリはAmazon FreeRTOS OTAライブラリを起動するとOTAライブラリがセルフテストを行い成功すればブートローダにSELFTEST_FLAG=OKとし結果を通知しシステム動作を開始する
            * 結果としてブートローダのウォッチドッグタイマが発動せずリセットは発行されず通常稼働となる
              * ブートローダは次回起動時TESTING状態&SELFTEST_FLAG=OKを検出するのでその時点でファームウェア正当性確認を行い、問題なければVALID状態に変更し、旧ファームウェアを削除し、ユーザアプリに制御を渡す(最初に戻る)
        * TESTING状態でユーザアプリはAmazon FreeRTOS OTAライブラリを起動するとOTAライブラリがセルフテストを行い失敗すればブートローダにSELFTEST_FLAG=FAILとし結果を通知し **<<セルフリセット=2回目>>** しブートローダに制御を渡す
        * またはTESTING状態でユーザアプリはAmazon FreeRTOS OTAライブラリを起動するとOTAライブラリがセルフテストを行いネットワーク設定不良等で無応答になればブートローダが仕掛けたウォッチドッグタイマが発動し **<<セルフリセット=2回目>>** しブートローダに制御が渡る
            * 結果として自動的にリセットされる
                * ブートローダは次回起動時TESTING状態&SELFTEST_FLAG=FAILまたはSTARTEDを検出するのでその時点で旧ファームウェアを実行領域に戻すためバンクスワップし、 **<<セルフリセット=3回目>>** しブートローダに制御が渡る
                    * ブートローダはtemporary areaのライフサイクルがTESTINGかつSELFTEST_FLAG=NOT_STARTED以外を検出するとtemporary areaを削除し、execute area に入っている旧ファームウェアをユーザアプリとして制御を渡す(最初に戻る)
* 最後に「「セルフテストが失敗するならば、ブートローダは直前の正常なイメージにロールバックできなければならない」という項目と「セルフテストを行うためには新しいイメージを起動し実際にネットワーク通信を試みてみる必要がある」事実が相反しており矛盾しているようにも思える」の検証
    * 「セルフテストを行うためには新しいイメージを起動」は実際の新しいイメージの起動に当たらないと解釈すれば矛盾ではないと捉えられ、かつ、上記の通りセルフテストに成功するならばそのケースにおいてはファームウェアアップデート時にセルフテスト1回で済むため、一般電子機器の挙動と等しくなり、懸念はすべて解消された
* このあたり認識ずれが無いようそのうち図解したほうがよいだろう

```
<<ブートローダ/ファームウェアイメージが保有するファームウェアイメージの状態>>
#define LIFECYCLE_STATE_BLANK		(0xff)
#define LIFECYCLE_STATE_TESTING		(0xfe)
#define LIFECYCLE_STATE_INSTALLING	(0xfc) // 本フラグの説明は今後掲載予定。ブートローダとユーザアプリを合成したMOTファイルを一括ダウンロードしたときの初期状態。うまく整合すればLIFECYCLE_STATE_VALIDに遷移する
#define LIFECYCLE_STATE_VALID		(0xf8)
#define LIFECYCLE_STATE_INVALID		(0xf0)
```
## RX65Nでの実装方針(前提条件おさらい)
### フラッシュメモリの仕様おさらい
* RX65N世代以降は、フラッシュメモリのコードフラッシュ領域はデュアルバンク機構を備えており、物理メモリ量2MB(max)を2分割できる
    * 以降の例では物理メモリ量は2MBを前提に説明する(実際はROM容量1.5MB版などもあるので自分が使用するマイコンのROM容量を正しく認識すること)
* RX65Nではこのモードを「デュアルモード」と呼称している
* 「デュアルモード」では、「バンクスワップ」と呼ばれる機能を使うことができる
* 本稿では、以下のようにバンク面を定義する。bank0は実行面(execute area)、bank1はバッファ面(temporary area)である。

```
 +---------------------------------+ 0xFFE00000 +
 |                                 |            |
 |       temporary area            |            | bank1
 |                                 |            |
 +---------------------------------+ 0xFFF00000 +
 |                                 |            |
 |       execute area              |            | bank0
 |                                 |            |
 +---------------------------------+ 0xFFFFFFFF + <- reset vector
```

* バンクスワップを実行すると(具体的にはフラッシュAPIのR_FLASH_Control()でバンクスワップコマンドを発行した後にリセット)、bank0にあるコードとbank1にあるコードがスワップ(入れ替わる)する。
* これにより、execute areaでファームアップデート動作（インターネット経由でのイメージのダウンロードなど）を行い、temporary areaにイメージを書き込み、仕上がったらバンクスワップすることで、ファームウェアアップデート動作が実現できる
* temporary areaへの新しいファームウェアイメージのダウンロード後にイメージの正当性検証を行い正しければソフトウェアリセットを実行、その後ブートローダが起動しブートローダがexecute areaにスワップされてきた新しいファームウェアイメージを検証し、正しければ起動する。（古いイメージがtemporary areaに残っているので削除する)

### フラッシュメモリの仕様おさらい: 補足①
* このスワップ動作がない場合は、bank0用のファームウェア、bank1用のファームウェアといった形でコンパイル時にどちらのバンク用のファームウェアなのかを識別して管理する必要があった
* 常にexecute area面で実行することを制限にすることで、この管理が不要となる
* デュアルバンク機構は、1チップでファームウェアアップデートを実現するための常套手段である
* 1チップでファームアップデートを実現する場合、新しいイメージを格納しておくためのバッファ領域がチップ内で必要となり、多くの場合はこれまでに説明した通り、「物理メモリ容量の半分をバッファとして使用する」
    * RX65Nは最大2MBのROM容量があるが、ユーザが使用できる量は1MBであることに注意
    * ファームウェアアップデート機能をワンチップで実現する場合は、この点を最初に認識する必要がある
    * 外部シリアルフラッシュ・EEPROM等のストレージを配するための部品代に制約がないならばこの限りではない
        * むしろ、元から外部シリアルフラッシュ・EEPROMを持ったシステムのMCU部にファームウェアアップデート機能を追加するケースにおいては、RX65Nのようにデュアルバンク機構をもったMCUであったとしても、バッファ領域を外部シリアルフラッシュ・EEPROMとし、MCU内部フラッシュメモリを全面ユーザ領域とするのが健全であろう

### フラッシュメモリの仕様おさらい: 補足②
* 従来のフラッシュメモリ内蔵マイコンは、フラッシュメモリ書換時にはRAMにファームウェア書換動作を行うプログラムを配置し、RAMにプログラムカウンタを飛ばし、RAM上からフラッシュメモリ書換コマンドを実行しなければならなかった
* このため、システム動作を維持したままフラッシュメモリを書き換えることは非常に難しかった
* RX65Nのようにバンク構造を持つフラッシュメモリ内蔵マイコンでは、BGO(バックグラウンドオペレーション)機能により、この問題を回避できる製品が存在する
* BGO機能を使うことで、例えばbank0にbank1に対するファームウェア書換動作を行うプログラムを配置し実行することが可能となる
* このとき、割り込みベクタおよび割り込みベクタのジャンプ先にある割り込み処理関数もすべてbank0に配置しておけば、システム動作を維持したままフラッシュメモリを書き換えることが非常に容易となる

### ブートローダとファームウェアアップデート機構
* ファームウェアアップデート機構には以下2大処理が必要である
    1. ブートローダ機構(起動時のファームウェア正当性確認など)
    1. ファームウェアダウンロード&書換機構
* ブートローダ動作は、ユーザアプリ起動前に行われる
* ファームウェアダウンロード&書換動作は、ユーザアプリ起動中に行われる
* ブートローダとユーザアプリはそれぞれ独立していなければならない（依存関係があってはならない）
* ブートローダ用のプロジェクトと、ユーザアプリ用のプロジェクトを分割して作る必要がある
* 依存関係は、ブートローダ動作完了時にユーザアプリにジャンプする命令とその引数であるユーザアプリのエントリポイント（疑似リセットベクタ）にのみ存在する
    * この依存関係も、絶対アドレス指定で固定とし、これ以外のプロジェクト間の依存関係は排除しておく
* ここまではブートローダは「ブート時」の動作を規定する説明をしてきたが、もうひとつ、ブートローダは初期ファームウェアの「ロード時」の動作も担う

### メモリマップ定義
* ファームウェアアップデート機構を実現するためのRX65Nのメモリマップを以下のように定義する
* contents は初期状態(ブランクチップ)ではblankとし、以降説明時に何かを書き込んだ場合、contents部分が新しいデータ名に置き換わる

```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  contents            | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  contents            | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user program        |  contents            | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  contents            | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF- <- reset vector
```

* ブートローダ用の256KBはブート時に実行したい処理に依存するため、ユーザ依存である
* 256KBは相当余裕のある数値であるが、ネットワーク経由の初期ファームロードを考える場合はAmazon FreeRTOSなどのネットワークスタックをブートローダに入れなければならずその場合は不足するかもしれない
* 逆にネットワークロードが不要で、初期ファームウェアのロード時にUARTを使う場合は少ない容量(16KB等)で済む場合もある
* 本稿ではネットワーク経由の初期ファームロードも想定に入れているため、その動作に十分な256KBとした
    * (実際は現状最も採用頻度の高いと思われるUARTによる初期ファームウェアのロードを実現しており、256KB中の32KB程度の容量しか使っていない)
* この場合、ユーザアプリが使用できるROM容量は768KBとなる。Amazon FreeRTOSはこの768KB側に格納される
* Bootloader(mirror)というのは、バンクスワップ後にbank0とbank1の内容が入れ替わったあとでも、まったく同じBootloaderが動作するようにするために必要な部分である
    * マイコンとしてのリセットベクタが0xFFFFFFFCであるため、バンクスワップ動作に備えてbank0とbank1の下位エリアには同じBootloaderを仕込んでおく必要がある
* user program の先頭0x300バイトはBootloaderがuser programを検証するための署名データ等を入れる領域のため、user programの開始アドレスは0x300バイト後方にずらしてセクション設定を行う必要がある
* ブートローダは本来immutable(不変)であるべきだが、ブートローダに不具合があり更新したいケースと相反する
    * この課題の暫定対策は以下のいずれかと考えられる
        * セキュリティ要件であるimmutable(不変)を諦めてブートローダを更新できる仕組みを入れる
        * 市場投入後に不具合が発生しない程度のシンプルなブートローダ機能に留める（ネットワークスタック等はブートローダに入れ込まない、等）
    * この課題の恒久対策は以下と考えられる
        * マイコン機能として以下をハードウェア実装する
            * ユーザ指定の特定領域の署名検証機能および署名値の更新機能
            * ユーザ指定の署名検証用公開鍵のマイコンへの登録（書込み）機能

### ファームウェア書き込み順序
1. ブランクチップを用意する
1. BootloaderをROMライタで書き込む
1. Bootloaderを実行し、Bootloader(mirror)をセルフプログラミングでコピー
1. Bootloaderのロード機能を使用し、temporary areaにinitial firmwareを書き込みソフトウェアリセット
1. Bootloaderがtemporary areaのinitial firmwareが正しいことを検証する
1. ソフトウェアリセットを発行し、バンクスワップする
1. bank0に再配置されたBootloader(mirror)がbank0に再配置されたtemporary areaにあるinitial firmwareが正しいことを検証する
1. FAWによって、Bootloader(mirror), user program, Bootloaderにロックをかける。フラッシュAPIのR_FLASH_Control()でできる。このとき、FSPR "0" を書けばFAWが永久にロックされる。危険なのでユーザがソースコードの該当行を書き換えて使用することにしている。
FSPRの設定変更のためのコード：[link](https://github.com/renesas/amazon-freertos/blob/304131c12542c8e3a92ac9e06511876ffd43bf6a/vendors/renesas/rx_mcu_boards/rx_driver_package/v125/r_flash_rx/src/flash_type_4/r_flash_type4.c#L188)
* 具体的な変更方法
    * r_flash_type4.cの「faw.BIT.FSPR = 1;」を「faw.BIT.FSPR = 0;」にする
    * ブートローダにおいてBootloader(mirror)のコピーが終わったところで、フラッシュAPIのR_FLASH_Control()でFAWレジスタ設定を行う⇒この時点でロックがかかる
        * [FAWロックをかける位置](https://github.com/renesas/amazon-freertos/blob/304131c12542c8e3a92ac9e06511876ffd43bf6a/projects/renesas/rx65n-rsk/e2studio/boot_loader/src/boot_loader.c#L406)
* FAWの意味合い
    * FAW=Flash Access Windowの略。「アクセスできる窓」という意味であり、FAWの対象範囲「外」がロック対象となる。
    * つまり、FAWに設定すべきは、buffer領域である。
* バンクスワップするとFAWの設定範囲もスワップされるのではないか？
    * されない。
    * 例えば下図において、FAWに0xFFE00000-0xFFEC0000を設定しバンクスワップしても、FAWは0xFFE00000-0xFFEC0000のまま。
9. Bootloader(mirror)がinitial firmwareにジャンプする（initial firmwareが起動する）
1. initial firmwareがtemporary areaにnext firmwareを書き込む
1. initial firmwareがtemporary areaのnext firmwareが正しいことを検証する
1. ソフトウェアリセットを発行し、バンクスワップする
1. bank0に再配置されたBootloaderがbank0に再配置されたnext firmwareが正しいことを検証し、bank1に残っているinitial firmwareを消去する <ロールバック禁止はセキュリティ要件であるので、セキュリティを気にしない場合は古いファームウェアを残しておいてもよいが非推奨>
1. Bootloaderが次期ファームウェアにジャンプする（next firmwareが起動する）
1. 以下繰り返し

### ファームウェア書き込み順序(図解)
1. ブランクチップを用意する
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  blank               | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user program        |  blank               | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  blank               | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF- <- reset vector
```
2. BootloaderをROMライタで書き込む
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  blank               | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user program        |  blank               | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF- <- reset vector
```
3. Bootloaderを実行し、Bootloader(mirror)をセルフプログラミングでコピー
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user program        |  blank               | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF- <- reset vector
```
4. Bootloaderのロード機能を使用し、temporary areaにinitial firmwareを書き込みソフトウェアリセット
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  initial firmware    | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user program        |  blank               | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF- <- reset vector
```
5. Bootloaderがtemporary areaのinitial firmwareが正しいことを検証する
6. ソフトウェアリセットを発行し、バンクスワップする
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank0
 |                      |  Bootloader(mirror)  |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user program        |  initial firmware    | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank1
 |                      |  Bootloader          |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF- <- reset vector
```
7. Bootloader(mirror)がinitial firmwareを検証する
8. FAWによって、Bootloader(mirror), user program, Bootloaderにロックをかける。フラッシュAPIのR_FLASH_Control()でできる。このとき、FSPR "0" を書けばFAWが永久にロックされる。危険なのでユーザがソースコードの該当行を書き換えて使用することにしている。
FSPRの設定変更のためのコード：[link](https://github.com/renesas-rx/amazon-freertos/blob/82e5e4059cbd3c252241d7c11cf379fcddb2184d/lib/third_party/mcu_vendor/renesas/rx_mcu_boards/rx_driver_package/v120/r_flash_rx/src/flash_type_4/r_flash_type4.c#L428)
* 具体的な変更方法
    * r_flash_type4.cの「faw.BIT.FSPR = 1;」を「faw.BIT.FSPR = 0;」にする
    * ブートローダにおいてBootloader(mirror)のコピーが終わったところで、フラッシュAPIのR_FLASH_Control()でFAWレジスタ設定を行う⇒この時点でロックがかかる
        * [FAWロックをかける位置](https://github.com/renesas-rx/amazon-freertos/blob/9874706050109d710461cdcf75d1b931e55bfaac/demos/renesas/rx65n-rsk/e2studio/ccrx/boot_loader/type2/src/boot_loader.c#L581)
* FAWの意味合い
    * FAW=Flash Access Windowの略。「アクセスできる窓」という意味であり、FAWの対象範囲「外」がロック対象となる。
    * つまり、FAWに設定すべきは、buffer領域である。
* バンクスワップするとFAWの設定範囲もスワップされるのではないか？
    * されない。
    * 例えば下図において、FAWに0xFFE00000-0xFFEC0000を設定しバンクスワップしても、FAWは0xFFE00000-0xFFEC0000のまま。
9. Bootloader(mirror)がinitial firmwareにジャンプする（initial firmwareが起動する）
10. initial firmwareがtemporary areaにnext firmwareを書き込む
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  next firmware       | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank0
 |                      |  Bootloader(mirror)  |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user program        |  initial firmware    | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank1
 |                      |  Bootloader          |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF- <- reset vector
```
11. initial firmwareがtemporary areaのnext firmwareが正しいことを検証する
12. ソフトウェアリセットを発行し、バンクスワップする
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  initial firmware    | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user program        |  next firmware       | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF- <- reset vector
```
13. Bootloaderがnext firmwareを検証し、temporary areaに残っているinitial firmwareを消去する <ロールバック禁止はセキュリティ要件であるので、セキュリティを気にしない場合は古いファームウェアを残しておいてもよいが非推奨>
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user program        |  next firmware       | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF- <- reset vector
```
14. Bootloaderが次期ファームウェアにジャンプする（next firmwareが起動する）
15. 以下繰り返し(9に戻る)

## 電源断対策
* ブートローダの重要要件として、イメージの正当性検証がある
* イメージが壊れたまま実行すると、壊れた命令をCPUが取り込み不正命令実行割り込みが起きてシステムが停止するためである
* この対策として、システム起動時にイメージ全体の署名を検証（またはハッシュチェック）して、1ビットたりとも間違った値になっていないことを検証しなければならない
* 署名検証やハッシュではなく、16bit のチェックサムでOKなのでは、という誤解があるが、たとえば隣り合う16ビットが入れ替わるような壊れ方をした場合、総和自体は変わらずチェックサムが合ってしまう問題がある
* 従ってイメージの正当性検証には署名検証やハッシュを用いることが一般的である
    * 署名検証の場合は、限られた開発者（秘密鍵を持つ者）しか署名生成が出来ないメリットがある（一方で鍵のハンドリングを考える必要があるデメリットがある）
    * ハッシュの場合は、すべての開発者がハッシュを生成できるデメリットがある（一方で鍵のハンドリングを考える必要がないメリットがある）
         * と、一長一短なので、どちらも実現できるようにする
             * Amazon Web Servicesに繋ぐときは署名検証が推奨されているので署名検証方式とする
             * Amazon Web Servicesに繋がない場合かつ鍵のハンドリングを考えない場合は、ハッシュでもよい。
                 * ブートローダ自体はハッシュでも正当性検証ができるように作っておく
                 * ただしこれは公開鍵系暗号の概念を理解していない初心者向け、または公開鍵系暗号の概念を理解した上でセキュリティ実装にコストを掛けたくない上級者向けであり、基本的に非推奨

## データフラッシュを用いたシステム上定数データのハンドリング
* Amazon FreeRTOSはシステム動作中に必要になる鍵データや証明書データを不揮発性メモリに書き込むことをシステムに対し要求する
* RXマイコンの実装ではこの要求がきたときはフラッシュAPIを使用してデータフラッシュにAmazon FreeRTOSが必要とするデータを書き込んでいる
* このデータについても書き込み中に電源が落ちるなどのトラブル発生で壊れる可能性があるため、ハッシュ値を用いて正当性検証ができるようにしておく
* このデータ自体は署名検証されたAmazon FreeRTOSが書き込むため、署名検証ではなくハッシュ値確認で問題ない
### メモリマップ
```
                                                                             (section name)
+---------------------+---------------------------------------+ 0x00100000 + C_PKCS11_STORAGE
|                     | Amazon FreeRTOS PKCS const data       |   <8KB>    | 
|  const data of      +---------------------------------------+ 0x00102000 + C_PKCS11_STORAGE_MIRROR
|  user program       | Amazon FreeRTOS PKCS const data mirror|   <8KB>    | 
|                     +---------------------------------------+ 0x00104000 + 
|                     | free area for user program            |   <16KB>   | 
|---------------------+---------------------------------------+ 0x00108000 + <- reset vector
```

# ダウンロードデータフォーマット
* MOTファイルはデバイスに書き込む為の実データ以外のデータ（署名値など）を保持する機構がない
    * コメント的な機能があるようだが、規格で明確になってないので使わない
* MOTファイル等のテキストデータの場合、バイナリと比べてデータ量が増える傾向にある
    * Amazon FreeRTOS OTAではアップデータをAWSに配してインターネット経由で量産済みのN台に配信する
    * 単純にテキストとバイナリではデータ量に2倍の重み差があるため、OTA実行時のパケット代も2倍かかることになる
    * 従って、OTAで転送するデータフォーマットはバイナリ一択である
* ファームウェアアップデート時にファームウェアに対してSHAハッシュ値や署名値を持たせることは常套手段であるが組み込みシステム用のデータフォーマットに適切なものがないため、デファクトスタンダードが定まるか規格がなにか良いのが出てくるまで独自形式(.rsu(renesas secure update))を規定しそれを使用する
* 以下のようなフォーマットとする。
```
----------------------------------------------------------------------------------------------------
output *.rsu
reference: https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/microchip-bootloader.html
----------------------------------------------------------------------------------------------------
offset              component           contents name               length(byte)    OTA Image(Signed area)
0x00000000          Header              Magic Code                  7
0x00000007                              Image Flags                 1
0x00000008          Signature           Firmware Verification Type  32
0x00000028                              Signature size              4
0x0000002c                              Signature                   256
0x0000012c          Option              Dataflash Flag              4
0x00000130                              Dataflash Start Address     4
0x00000134                              Dataflash End Address       4
0x00000138                              Image Size                  4
0x0000013c                              Resereved(0x00)             196
0x00000200          Descriptor          Sequence Number             4               ---
0x00000204                              Start Address               4                |
0x00000208                              End Address                 4                |
0x0000020c                              Execution Address           4                |
0x00000210                              Hardware ID                 4                |
0x00000214                              Resereved(0x00)             236              |
0x00000300          Application Binary                              N               --- <- provided as mot file
0x00000300 + N      Dataflash Binary                                M                   <- provided as mot file
----------------------------------------------------------------------------------------------------
Magic Code              : Renesas
Image Flags             : 0xff アプリケーションイメージが空であり、決して実行されません。
                        　0xfe アプリケーションイメージがアップデート中でありテスト中であることを表します。
                          0xfc アプリケーションイメージが初期インストール中を表します。
                          0xf8 アプリケーションイメージが有効とマークされています。
                          0xf0 アプリケーションイメージは無効とマークされています。
                          0xe0 アプリケーションイメージはEnd of Lifeとマークされています。
Firmware Verification Type
                        : ファームウェア検証方式を指定するための識別子です。
                          例: sig-sha256-ecdsa
Signature/MAC/Hash size : ファームウェア検証に用いる署名値やMAC値やハッシュ値などのデータサイズです。
Signature/MAC/Hash      : ファームウェア検証に用いる署名値やMAC値やハッシュ値です。
Dataflash Flag          : 【RX MCU特有】データフラッシュ用のデータが含まれるか否かを表すフラグです。
Dataflash Start Address : 【RX MCU特有】データフラッシュの開始アドレスです。
Dataflash End Address   : 【RX MCU特有】データフラッシュの終了アドレスです。
Image Size              : OTA Imageのバイトサイズです。
Sequence Number         : シーケンス番号は、新しい OTA イメージを構築する前に増加させる必要があります。
                        　Renesas Secure Flash Programmerにてユーザが指定可能です。
                          ブートローダーは、この番号を使用してブートするイメージを決定します。
                          有効な値の範囲は 1～ 4294967295‬ です。 
Start Address           : デバイス上のOTA Imageの開始アドレスです。
                          Renesas Secure Flash Programmerが自動的に設定するため、ユーザ指定は不要です。
End Address             : イメージトレーラーを除く、デバイス上のOTA Imageの終了アドレスです。
                          Renesas Secure Flash Programmerが自動的に設定するため、ユーザ指定は不要です。
Hardware ID             : OTA Imageが正しいプラットフォーム用に構築されているかどうかを検証するために
                          ブートローダーによって使用される一意のハードウェア ID です。
                          例: 0x00000001    MCUROM_RX65N_2M_SB_64KB
```
* [MOT形式をRSU形式に変換するツール](https://github.com/renesas/Amazon-FreeRTOS-Tools)を作った
    * Visual Studio (C#) でデバッグ可能
    * 「MOTファイル変換ツール」と呼称
* 課題
    * Image Size を Descriptor に入れて OTA Image(Signed area) に含めなければならない
        * 現状常にバンク全面分をROMデータ化しているが、バンク全面にコードが詰まっているケースは少なく、特にネットワーク経由でダウンロードデータを配信する場合は転送データ量を1バイトでも削減すべきであり、従って常にROMデータ長は可変であることを前提としなければならない。
        * 2020/02/21 時点ではGitHub上各種コードは修正完了していないが、Image SizeはHardware IDの次に移動するものとする（修正したら本課題の説明は削除）
    * 将来データ暗号化を考える場合、OTA Image(Signed area)のうち、Descriptor は非暗号領域としたほうがよい。
        * ∵Image Sizeは平文にしておかないと、何バイト暗号化されているか不明になるため

## MOTファイル変換ツール使用方法
1. [exeファイル](https://github.com/renesas/Amazon-FreeRTOS-Tools/blob/master/Renesas%20Secure%20Flash%20Programmer.exe) を実行する
    * 注意：exeファイル単体では完全動作しない。DLLが必要。実行する場合はエクスプローラでDebugフォルダまでいき、他のDLLファイルがexeファイルと同じフォルダにある状態で実行すること。
1. "Initial Update"タブを押す (他の機能はTrusted Secure IPを使った高度なセキュアブート/アップデート機構を使いたい人向け。詳細はTrusted Secure IPドライバのマニュアル参照。[Trusted Secure IPドライバ](https://www.renesas.com/jp/ja/products/software-tools/software-os-middleware-driver/security-crypto/trusted-secure-ip-driver.html)はルネサス問い合わせで入手可能)
1. Select MCU で "RX65N(ROM 2MB)/Secure Bootloader=256KB"を選ぶ
1. Select Firmware Verification Type で 以下を選ぶ
    * "sig-sha256-ecdsa"
1. Output Binary Formatのチェックを入れる：ユーザアプリケーション(署名付き)をRSUファイル(バイナリフォーマット)で出力する設定
1. Firmware Sequence Number で 1 を入力 (未実装。今後シーケンス番号が増えないとアップデートできない仕組みを増やす予定)
1. Private Key Path に OpenSSLで作成した署名生成用の楕円曲線暗号の秘密鍵ファイル(PEM形式)を指定する
    * 参考: [OpenSSLでのECDSA+SHA256用の鍵ペア生成方法](https://github.com/renesas/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#openssl%E3%81%A7%E3%81%AEecdsasha256%E7%94%A8%E3%81%AE%E9%8D%B5%E3%83%9A%E3%82%A2%E7%94%9F%E6%88%90%E6%96%B9%E6%B3%95%E3%81%8A%E3%82%88%E3%81%B3%E3%83%86%E3%82%B9%E3%83%88%E7%94%A8%E3%81%AE%E7%BD%B2%E5%90%8D%E7%94%9F%E6%88%90%E6%A4%9C%E8%A8%BC%E6%96%B9%E6%B3%95)
1. File Path にユーザプログラムのMOTファイルを指定する
    * 書き込み全体の流れは、[実機動作確認方法](https://github.com/renesas/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#%E5%AE%9F%E6%A9%9F%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D%E6%96%B9%E6%B3%95) 参照
1. Generateボタンを押して userprog.rsu を出力する

## 開発中の新MOTファイル変換ツールの情報
* https://github.com/renesas/mot-file-converter
    * 参考: Select Output Format で"Bank0 User Program + Boot Loader (Motorola S Format)"を選ぶと、ブートローダとユーザプログラムを1枚のMOTファイルとして出力することが可能。量産工程ではこのほうが効率が良い。なぜならば1枚のMOTファイルをROMライタで書き込めばよいからである
    * 参考: Select Output Format で"Bank0 & Bank1 User Program + Boot Loader (Motorola S Format)"を選ぶと、ブートローダとユーザプログラム1(bank0用)とユーザプログラム2(bank1用)を1枚のMOTファイルとして出力することが可能。量産工程ではこのほうが効率が良い。なぜならば1枚のMOTファイルをROMライタで書き込めばよいからである

# OpenSSLでのECDSA+SHA256用の鍵ペア生成方法
* <CA証明書の作成>
```
$ openssl ecparam -genkey -name secp256r1 -out ca.key
using curve name prime256v1 instead of secp256r1
$ openssl req -x509 -sha256 -new  -nodes -key ca.key -days 3650 -out ca.crt
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:JP
State or Province Name (full name) [Some-State]:Tokyo
Locality Name (eg, city) []:Kodaira
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Renesas Electronics
Organizational Unit Name (eg, section) []:Software Development Division
Common Name (e.g. server FQDN or YOUR name) []:Ishiguro
Email Address []:hiroki.ishiguro.fv@renesas.com
```
* <楕円曲線暗号(パラメータはsecp256r1)の鍵ペアを生成>
```
$ openssl ecparam -genkey -name secp256r1 -out secp256r1.keypair
using curve name prime256v1 instead of secp256r1
```
* <鍵ペアの証明書を作成>
```
$ openssl req -new -sha256 -key secp256r1.keypair > secp256r1.csr
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:JP
State or Province Name (full name) [Some-State]:Tokyo
Locality Name (eg, city) []:Kodaira
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Renesas Electronics
Organizational Unit Name (eg, section) []:Software Development Division
Common Name (e.g. server FQDN or YOUR name) []:Ishiguro
Email Address []:hiroki.ishiguro.fv@renesas.com

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
```
* <CA証明書を使用して鍵ペアの証明書を作成>
```
$ openssl x509 -req -sha256 -days 3650 -in secp256r1.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out secp256r1.crt
Signature ok
subject=/C=JP/ST=Tokyo/L=Kodaira/O=Renesas Electronics/OU=Software Development Division/CN=Ishiguro/emailAddress=hiroki.ishiguro.fv@renesas.com
Getting CA Private Key
```
* <楕円曲線暗号(パラメータはsecp256r1)の秘密鍵を抽出>
```
$ openssl ec -in secp256r1.keypair -outform PEM -out secp256r1.privatekey
read EC key
writing EC key
```
* <楕円曲線暗号(パラメータはsecp256r1)の公開鍵を抽出>
```
$ openssl ec -in secp256r1.keypair -outform PEM -pubout -out secp256r1.publickey
read EC key
writing EC key
```

# OpenSSLでのテスト用の署名生成/検証方法
* <test.rsuに先にOpenSSLで作った秘密鍵で署名を付ける>
```
$ openssl dgst -sha256 -sign secp256r1.privatekey test.rsu > signature.dat
```
* <OpenSSL作った公開鍵で検証>
```
$ openssl dgst -sha256 -verify secp256r1.publickey -signature signature.dat test.rsu
Verified OK
```

# OTAジョブの作成
* AWS上で以下参考にOTAに関するIAMロールや、OTAジョブ生成を行う
    * [Amazon FreeRTOS 無線による更新](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/freertos-ota-dev.html)
* RX65Nマイコン固有の設定情報：
    * AWSサービス⇒IoT Core⇒管理⇒ジョブ⇒作成⇒OTA更新ジョブの作成⇒更新するデバイスの選択⇒作成済みの モノ を選択して次へ
    * 「新しいファームウェアイメージに署名します」を選択
    * 「コード署名プロファイル」を選択する
        * 選択するプロファイルがない場合は「作成」を押して[AWSでコード署名させる方法](https://github.com/renesas/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#aws%E3%81%A7%E3%82%B3%E3%83%BC%E3%83%89%E7%BD%B2%E5%90%8D%E3%81%95%E3%81%9B%E3%82%8B%E6%96%B9%E6%B3%95)に進む
    * 「S3 のファームウェアイメージを選択またはアップロードします」を選択し、新しいuserprog.rsuを選択
    * 「デバイスのファームウェアイメージのパス名」に「aaa」等と入力（内容不問）
    * 「OTA 更新ジョブの IAM ロール」を選択⇒次へ
    * 「ID」に任意の文字列を入れる（内容不問）⇒作成
* RX72N Envision Kit 向け解説だが少し詳しいOTAジョブの作成についての参考情報
    * https://github.com/renesas/rx72n-envision-kit/wiki/AWS%E3%81%A8FreeRTOS%E3%82%92%E7%94%A8%E3%81%84%E3%81%9FOTA%E3%81%AB%E3%82%88%E3%82%8B%E3%83%95%E3%82%A1%E3%83%BC%E3%83%A0%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88%E6%96%B9%E6%B3%95#freertos-%E7%84%A1%E7%B7%9A%E3%81%AB%E3%82%88%E3%82%8B%E6%9B%B4%E6%96%B0-%E3%81%AE%E5%90%84%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6

# AWSでコード署名させる方法
1. AWS IoT -> 管理 -> ジョブ -> 作成 -> Amazon FreeRTOS 無線通信経由 (OTA) の更新ジョブの作成 -> 更新するデバイスの選択 -> 新しいファームウェアイメージに署名します -> コード署名プロファイル
    * プロファイル名: なんでもOK
    * デバイスハードウェアプラットフォーム: Windows Simulator
    * コード署名証明書:
        * 証明書の選択: secp256r1.crt を指定
        * 証明書のプライベートキーを選択: secp256r1.privatekey を指定
        * 証明書チェーンを選択 (オプション): ca.crt
    * デバイスのコード署名証明書のパス名: なんでもOK
1. これでAWSにコード署名を実施させることができる。

# 実機動作確認方法
## 確実に動くビルド
* https://github.com/renesas/amazon-freertos/releases/tag/202002.00-rx-1.0.3
    * fix_GCC ブランチの以下コミットからタグを打っているので、クローン時等にこのコミット番号に切り替えること
        * https://github.com/renesas/amazon-freertos/commit/62ea96d3d9c88a0b8592891d37fb6f412f6b354d


## 動作確認済のボード
* RX65N RSK (Ether)
    * https://github.com/renesas/amazon-freertos/tree/fix_GCC/projects/renesas/rx65n-rsk/e2studio
* RX65N Cloud Kit (WiFi)
    * https://github.com/renesas/amazon-freertos/tree/fix_GCC/projects/renesas/rx65n-cloud-kit-uart-sx-ulpgn/e2studio

* 以下ではRX65N RSK (Ether)のファイル構成にて説明を行うが、他ボードにおける特筆事項は都度注釈を入れる

## 手順まとめ
1. e2 studio でboot_loaderプロジェクトとuser_applicationプロジェクトを読み込みビルド
    * [boot_loader](https://github.com/renesas/amazon-freertos/tree/fix_GCC/projects/renesas/rx65n-rsk/e2studio/boot_loader)
    * [user_application](https://github.com/renesas/amazon-freertos/tree/fix_GCC/projects/renesas/rx65n-rsk/e2studio/aws_demos)
1. user_applicationプロジェクトの [aws_demos_config.h](https://github.com/renesas/amazon-freertos/blob/8b295b8717fe271edac7cdd84c5ba54df6adabbf/vendors/renesas/boards/rx_mcu_boards/rx65n-rsk/aws_demos/config_files/aws_demo_config.h#L46) を以下のように変更
    * 変更前: #define CONFIG_OTA_UPDATE_DEMO_ENABLED 以外が選択されている場合
    * 変更後: #define CONFIG_OTA_UPDATE_DEMO_ENABLED
1. AWS関連のセットアップを以下参照して行う ([aws_clientcredential.h](https://github.com/renesas/amazon-freertos/tree/fix_GCC/demos/include/aws_clientcredential.h) と [aws_clientcredential_keys.h](https://github.com/renesas/amazon-freertos/tree/fix_GCC/demos/include/aws_clientcredential_keys.h) に 各種パラメータをセットできればセットアップ完了)
    * [デバイスをAWS IoTに登録する](https://github.com/renesas/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B)
    * RX65N Cloud Kit 等のWiFi対応のボードの場合、[aws_clientcredential.h](https://github.com/renesas/amazon-freertos/tree/fix_GCC/demos/include/aws_clientcredential.h) に接続先のアクセスポイントのSSIDとパスワードの設定をAWS関連設定に追加で行う必要がある
        * #define clientcredentialWIFI_SSID                    "wifi_ssid"
        * #define clientcredentialWIFI_PASSWORD                "password"
            * これら設定値は使用しているWiFiアクセスポイントのSSIDとパスワードで置き換えること
    * [Amazon FreeRTOS 無線による更新(OTAの実験をする場合)](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/freertos-ota-dev.html)
        * 参考: [RX72N Envision Kit による実験メモ](https://github.com/renesas/rx72n-envision-kit/wiki/AWS%E3%81%A8FreeRTOS%E3%82%92%E7%94%A8%E3%81%84%E3%81%9FOTA%E3%81%AB%E3%82%88%E3%82%8B%E3%83%95%E3%82%A1%E3%83%BC%E3%83%A0%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88%E6%96%B9%E6%B3%95)
        * 注意事項: AWS設定のみ参照すること。RX72N Envision Kitのファームウェアは鍵データをUART経由で入力できる機構を独自に追加しているが、Amazon FreeRTOSのデフォルト状態ではコンパイル時にソースコードに埋め込む方式であるため。
1. ファームウェア検証に使用する鍵をOpenSSLで作成する
    * [OpenSSLでのECDSA+SHA256用の鍵ペア生成方法](https://github.com/renesas/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#openssl%E3%81%A7%E3%81%AEecdsasha256%E7%94%A8%E3%81%AE%E9%8D%B5%E3%83%9A%E3%82%A2%E7%94%9F%E6%88%90%E6%96%B9%E6%B3%95)
1. ファームウェア検証にECDSA+SHA256を使用するため、ブートローダに署名検証用の公開鍵=secp256r1.publickeyを仕込む
    * [code_signer_public_key.h](https://github.com/renesas/amazon-freertos/tree/fix_GCC/projects/renesas/rx65n-rsk/e2studio/boot_loader/src/key/code_signer_public_key.h)
```
#define CODE_SIGNENR_PUBLIC_KEY_PEM \
"-----BEGIN PUBLIC KEY-----"\
"MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEWiAlaCQGEgIKoP+qk7Uqc/ME/hjw"\
"amq1v/z/LWx15CKig59Pd3+ar2RFOlMMOhIfkYgS+Ha7tH+w0ggnKDrUug=="\
"-----END PUBLIC KEY-----"\
```
6. ファームウェア検証にECDSA+SHA256を使用するため、アプリケーションに署名検証用の公開鍵(証明書形式)=secp256r1.crtを仕込む
    * *.crtファイルのままだと、改行コードなどの1行末処理が必要なので注意。特に "\n" については忘れがちなので要注意。
    * [aws_ota_codesigner_certificate.h](https://github.com/renesas/amazon-freertos/tree/fix_GCC/demos/include/aws_ota_codesigner_certificate.h)
```
static const char signingcredentialSIGNING_CERTIFICATE_PEM[] =
"-----BEGIN CERTIFICATE-----\n"\
"MIICYDCCAgYCCQDqyS1m4rjviTAKBggqhkjOPQQDAjCBtzELMAkGA1UEBhMCSlAx\n"\
"DjAMBgNVBAgMBVRva3lvMRAwDgYDVQQHDAdLb2RhaXJhMRwwGgYDVQQKDBNSZW5l\n"\
"c2FzIEVsZWN0cm9uaWNzMSYwJAYDVQQLDB1Tb2Z0d2FyZSBEZXZlbG9wbWVudCBE\n"\
"aXZpc2lvbjERMA8GA1UEAwwISXNoaWd1cm8xLTArBgkqhkiG9w0BCQEWHmhpcm9r\n"\
"aS5pc2hpZ3Vyby5mdkByZW5lc2FzLmNvbTAeFw0xOTExMTYwMTI3NTBaFw0yOTEx\n"\
"MTMwMTI3NTBaMIG3MQswCQYDVQQGEwJKUDEOMAwGA1UECAwFVG9reW8xEDAOBgNV\n"\
"BAcMB0tvZGFpcmExHDAaBgNVBAoME1JlbmVzYXMgRWxlY3Ryb25pY3MxJjAkBgNV\n"\
"BAsMHVNvZnR3YXJlIERldmVsb3BtZW50IERpdmlzaW9uMREwDwYDVQQDDAhJc2hp\n"\
"Z3VybzEtMCsGCSqGSIb3DQEJARYeaGlyb2tpLmlzaGlndXJvLmZ2QHJlbmVzYXMu\n"\
"Y29tMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEWiAlaCQGEgIKoP+qk7Uqc/ME\n"\
"/hjwamq1v/z/LWx15CKig59Pd3+ar2RFOlMMOhIfkYgS+Ha7tH+w0ggnKDrUujAK\n"\
"BggqhkjOPQQDAgNIADBFAiArP+9pg0eWqaIkC77T8nDHs9r+18KKvntIDoo9FhKW\n"\
"gQIhAO75WVGyGt58QCGNx3wMcbaDgJ4Xpqj0SWTWdxdz0jh1\n"\
"-----END CERTIFICATE-----\n";
```
7. user_applicationプロジェクトのリセットベクタ周りのセクション設定をデバッグ用からブートローダから起動する用に変更し、再ビルド
    * デバッグ用: 0xFFFFFF80=EXEPTVECT, 0xFFFFFFFC=RESETVECT
    * ブートローダから起動する用: 0xFFFBFF80=EXEPTVECT, 0xFFFBFFFC=RESETVECT
        * OTA用のプロジェクトは、この設定不要。「ブートローダから起動する用」に設定済み
        * OTA用のプロジェクトを詳細デバッグしたいときは「デバッグ用」の設定に変更することでデバッグ可能
1. user_applicationのMOTファイル「aws_demos.mot」をMOTファイル変換ツールで変換する（userprog.rsuに変換される）
    * [MOTファイル変換ツール](https://github.com/renesas/Amazon-FreeRTOS-Tools)
    * [MOTファイル変換ツールの使用方法](https://github.com/renesas/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#mot%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%A4%89%E6%8F%9B%E3%83%84%E3%83%BC%E3%83%AB%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)
1. RX65N RSKのG1CUSB端子とPCを繋ぎ、PCでCOMポートを開きターミナルソフト起動
    * ボーレート: 115200 bps
    * データ: 8bit
    * パリティ: none
    * ストップ: 1bit
    * フロー制御: none
    * 改行コード: CRLF
1. ターミナルソフトは [Tera Term](https://osdn.net/projects/ttssh2/) 4.105以降を使用する
    * [シリアル接続における高速なファイル転送](https://ttssh2.osdn.jp/manual/4/ja/setup/teraterm-trans.html#FileSendHighSpeedMode) を OFF にする
        * Tera Term -> 設定 -> 設定の読み込み -> TERATERM.INI を テキストエディタで開く -> 設定を変更 -> 保存 -> Tera Term再起動
    * ファイル -> ファイル送信 -> オプション「バイナリ」にチェック -> userprog.rsu を指定
1. RX65N RSKにACアダプタで給電する
1. e2 studio でboot_loaderプロジェクトをRX65Nにダウンロードする
1. e2 studio でboot_loaderプロジェクトを実行する
1. ターミナルソフトに以下のようなメッセージが出ることを確認
1. LIFECYCLE_STATE_BLANK が LIFECYCLE_STATE_UNKNOWNになる場合は、デバッガでファームウェアをダウンロードするときの設定を見直すこと
    * e2 studioのデフォルトはコードフラッシュ上書き設定になっているため、何か書き込み済みのチップで実験するとLIFECYCLE_STATE_UNKNOWNになる。
    * e2 studioの場合、以下手順でチップ全消去してからダウンロード設定となる。(デフォルトだと単なる上書きなので注意)
        * 「プロジェクト・エクスプローラー」⇒「プロジェクト上で右クリック」⇒「デバッグ」⇒「デバッグの構成」⇒「Renesas GDB Hardware Debugging」にある「boot_loader HardwareDebug」⇒「Debugger」⇒「デバッグ・ツール設定」⇒「内部フラッシュメモリーの上書き」の右端のボタン⇒「すべて選択解除」（これで消去してから上書きになる）
```
-------------------------------------------------
RX65N secure boot program
-------------------------------------------------
Checking flash ROM status.
bank 0 status = 0xff [LIFECYCLE_STATE_BLANK]
bank 1 status = 0xff [LIFECYCLE_STATE_BLANK]
bank info = 1. (start bank = 0)
start installing user program.
erase bank1 secure boot mirror area...OK
copy secure boot (part1) from bank0 to bank1...OK
copy secure boot (part2) from bank0 to bank1...OK
========== install user program phase ==========
erase install area (data flash): OK
erase install area (code flash): OK
send "userprog.rsu" via UART.
```
16. Tera Termのファイル⇒ファイルを送信で「ファイルを送信」ウィンドウが開く
1. オプション「バイナリ」にチェックを入れて、userprog.rsuを指定し送信開始
1. user_application (userprog.rsu) のインストールが始まる
1. すべてのインストールが終わると再起動して、boot_loader経由でuser_applicationが起動してくる
1. バージョンデータ値を増加させ(0.9.2 -> 0.9.3等)、再ビルド
    * [aws_application_version.h](https://github.com/renesas/amazon-freertos/blob/master/demos/include/aws_application_version.h)
1. 再度[MOTファイル変換ツール](https://github.com/renesas/Amazon-FreeRTOS-Tools)を使ってuserprog.rsu を生成
    * このとき、MOTファイル変換ツールのタブは"Initial Firm" ではなく、"Update Firm" を選択する
        * SDカードからファームアップデートする場合などはSelect Firmware Verification Type に "sig-sha256-ecdsa" などを指定し本ツールで署名を付与することも可能
        * またAWSに署名を付与させる方法ではユーザの秘密鍵をAWSに預ける必要があり、実運用においては自前で秘密鍵を管理することが望ましい(具体的方法を検討中)
1. OTAジョブが参照するS3のOTA対象フォルダにuserprog.rsuを格納
    * OTAジョブの作成、S3の設定については、「[OTAジョブの作成](https://github.com/renesas/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#ota%E3%82%B8%E3%83%A7%E3%83%96%E3%81%AE%E4%BD%9C%E6%88%90)」の項目を参照
1. boot_loader 経由でaws_demosを実行するとaws_demos 上のOTAエージェントがS3上のuserprog.rsuを検出し、RX65Nのファームウェアが書き変わり、自動的にリブートしてファームアップデートが完了。
1. AWS画面上のOTAのジョブも「成功」表記に変わる

# OTA性能イメージ
* マイコンにBGO機能(BackGround Operation)があることを前提とする
* BGO機能とは、フラッシュ書換中にフラッシュ上の命令コードをCPUがフェッチできる機能
* これにより、フラッシュ書換完了を待つ間、AWSと通信し次の書換対象のデータ受信が可能となる。=フラッシュ書換処理と通信処理の重畳
* AWSにアップデート用データ(1MB分)を配置し、RX65N内のフラッシュメモリ2MBの内、バンク1面分の1MBをインターネット経由で書き換えるケースで性能を考察する
    * Amazon FreeRTOS v1.4.7 の場合 (確認済み実績値)
        * 約20秒：(1MB分のOTA実行処理(約20秒) + インターネット通信時間) > 1MB分のフラッシュの書換時間 (typ で 約3秒)
    * Amazon FreeRTOS 201908.00 の場合 (実験中の設計目標値)
        * 約3秒：(1MB分のOTA実行処理(ほぼゼロ) + インターネット通信時間) < 1MB分のフラッシュの書換時間 (typ で 約3秒)
* インターネット通信時間が曲者で、AWSとマイコン間のレイテンシと、マイコン側で持てるTCP受信ウィンドウ容量に大きく依存する
    * 十分にFreeRTOS+TCPの設定値がチューニングできていれば、RX65NでSSL通信はセキュリティIPで加速無しでも3Mbps出るので、1MBの転送にかかる時間は3秒以内に収まる
    * 以下にAWSとマイコン間のレイテンシと、マイコン側で持てるTCP受信ウィンドウ容量の組み合わせによるケーススタディを示す
        * AWSとマイコン間のレイテンシが悪い=200ms程度と仮定
            * TCPウィンドウウィングメカニズムを使わない場合、1パケット1500バイト程度に対しACKが戻ってきて送信完了と見做されるまでレイテンシ分(=200ms)の時間がかかる。つまり1秒間に1500バイト×5=7500バイト転送可能。1MBの転送に133秒かかる。
            * TCPウィンドウウィングメカニズムを使う場合、送信元(AWS)は送信先(マイコン)のTCP受信ウィンドウに空きが存在する限りACKを待たずに連続パケットを送信する。マイコン側でTCP受信ウィンドウを10個持つ場合(1500×10で15KBのRAMを割り当てる)、1パケット1500バイト程度×10個に対しACKが戻ってきて送信完了と見做されるまでレイテンシ分(=200ms)の時間がかかる。つまり1秒間に1500バイト×5×10=75000バイト転送可能。1MBの転送に13.3秒かかる。
        * AWSとマイコン間のレイテンシが良い=20ms程度と仮定
            * TCPウィンドウウィングメカニズムを使わない場合、1パケット1500バイト程度に対しACKが戻ってきて送信完了と見做されるまでレイテンシ分(=20ms)の時間がかかる。つまり1秒間に1500バイト×50=75000バイト転送可能。1MBの転送に13.3秒かかる。
                * 実際はこの限りではなく、多くのTCP/IP実装体は、「2個パケット受信を待ってからACKを返信する」という推奨ルールにより1個パケット受信したからといって即座にACKを返信するとは限らない。Windowsの場合1個だけパケットを受け取ったときは200msのタイムアウト時間を待ってACKを返信する。従って、TCP/IPの送信側は最低限2個パケットをACKを待たず送信できるよう、TCP送信ウィンドウは2個分の3000バイト用意しておくのがセオリーとなる。([FreeRTOS+TCPもデフォルト3000](https://github.com/renesas-rx/amazon-freertos/blob/3d9d11573132f6dc9b8742b0d7d2ab82ab4ab0af/demos/renesas/rx65n-rsk/common/config_files/FreeRTOSIPConfig.h#L284))
                * TCPウィンドウウィングメカニズムを使わない場合、上述のタイムアウト時間200msが1パケット送受信毎に発生する上、この200msという時間も実装体によってまちまちである。どの実装体も概ね200ms程度の時間を待つため、TCPウィンドウイングメカニズムを使わない場合は転送速度が著しく遅くなることを考慮に入れたい。
            * TCPウィンドウウィングメカニズムを使う場合、送信元(AWS)は送信先(マイコン)のTCP受信ウィンドウに空きが存在する限りACKを待たずに連続パケットを送信する。マイコン側でTCP受信ウィンドウを10個持つ場合(1500×10で15KBのRAMを割り当てる)、1パケット1500バイト程度×10個に対しACKが戻ってきて送信完了と見做されるまでレイテンシ分(=20ms)の時間かかる。つまり1秒間に1500バイト×50×10=750000バイト転送可能。1MBの転送に1.33秒かかる。
        * [TCPウィンドウイングのON/OFFを決めるFreeRTOS+TCPの設定値](https://github.com/renesas/amazon-freertos/blob/304131c12542c8e3a92ac9e06511876ffd43bf6a/vendors/renesas/rx_mcu_boards/boards/rx65n-rsk/aws_demos/config_files/FreeRTOSIPConfig.h#L225)

# 通信性能に関する考察
* [RX65N内蔵セキュリティIPを活用したSSL TLS層の通信性能評価](https://github.com/renesas/amazon-freertos/wiki/RX65N%E5%86%85%E8%94%B5%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3IP%E3%82%92%E6%B4%BB%E7%94%A8%E3%81%97%E3%81%9FSSL-TLS%E5%B1%A4%E3%81%AE%E9%80%9A%E4%BF%A1%E6%80%A7%E8%83%BD%E8%A9%95%E4%BE%A1)

# 量産時のメモリ保護に対する考慮
* ここまでで説明した内容は、システム動作中の保護に対する考え方である
* 一般的には量産時にデバッガやROMライタ接続を禁止してセキュリティ強度を引き上げる考え方もあり、RXマイコンでは以下のようなメモリ保護機能がある。
    * https://www.renesas.com/jp/ja/doc/products/mpumcu/apn/rx/002/r01an0896jj0400-rx.pdf

# セキュリティに関する考察
* AWS接続に必要な「クライアント証明書」「クライアント秘密鍵」は、ユーザ認証における「ID」「パスワード」に相当する
* 本システムにおいては「クライアント証明書」「クライアント秘密鍵」が平文のままフラッシュメモリ上に配置されており、ROMライタなどで容易く外部から読み出せてしまう
* アタッカがこれを悪用すると、当該AWSアカウントに不正ログインされ、大量に通信が発生した場合、当該AWSアカウントに大量の課金請求が届く可能性がある
* 量産製品に搭載する場合、メモリプロテクトをかけることを推奨
    * さもないと、市場に出回っている製品からマイコンを剥がし、ROMライタにセットしROMライタからフラッシュメモリを読み出すことが可能
* メモリプロテクトがかかっていても専用機材を用いて物理的にメモリ内容を読み出すアタッカも存在するかもしれない
* ソフトウェアに不具合がある場合、任意コード実行が可能となり、上記のような特殊なアタックをせずともリモートでマイコン内部の任意のメモリ空間の内容を読み出せてしまうかもしれない
    * ソフトウェア不具合を利用した任意コード実行例
        * ソフトウェア不具合を抱える関数の戻り番地が格納されているスタックメモリにソフトウェア不具合を利用して空き領域にジャンプするコードを埋め込み、その空き領域に悪意のある第三者のコード(任意コード)を埋め込む
        * 特にスタックメモリに配置される変数(配列・ポインタ)のアクセス範囲が厳密ではないコードの場合、スタックメモリに不正アクセスしやすい
* 従って、特に「クライアント秘密鍵」においてはRXファミリ内蔵のTrusted Secure IPを用いて暗号化した状態でデータフラッシュに保存することが望ましい
    * Amazon FreeRTOSとTrusted Secure IPの連携については鋭意開発中
        * 参考(執筆中)
            * [[RX65N内蔵セキュリティIP Trusted Secure IP]]
            * [[モノの証明書に紐づく秘密鍵等の重要データをTrusted Secure IPで秘匿する方法]]
            * [[SSL TLS通信のマスターシークレットをTrusted Secure IPで秘匿する方法]]

# tips
* boot_loader および aws_demos のデバッグ
    * https://github.com/renesas/rx72n-envision-kit/wiki/%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E6%96%B9%E6%B3%95#boot_loader-%E3%81%8A%E3%82%88%E3%81%B3-aws_demos-%E3%81%AE%E3%83%87%E3%83%90%E3%83%83%E3%82%B0

# AWS IoT Console ではできない OTA関連の AWS CLI の役に立つコマンド
* コード署名プロファイルのリストを取得
```
$ aws signer list-signing-profiles
```
* コード署名プロファイルを削除
```
$ aws signer cancel-signing-profile --profile-name <user_profile_name>
```
