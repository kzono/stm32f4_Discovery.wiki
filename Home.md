[STM32F4 Discovery を使おう！](https://github.com/kzono/stm32f4_Discovery/wiki/STM32F4-Discovery-%E3%82%92%E4%BD%BF%E3%81%8A%E3%81%86%EF%BC%81)

* 本家　[STMicroelectronics](http://www.st.com/web/en/catalog/mmc/FM141/SC1169/SS1577/LN11)
* 分家  [ST Japan](http://www.st-japan.co.jp/web/jp/catalog/mmc/FM141/SC1169/SS1577/LN11)

# 無線スピーカーを作ろう！
STM32F4 Discovery はオーディオ関連のデバイスが充実している。DACやデジタルアンプICが乗っている。
また、F4なので浮動小数点演算器がついていたはず。音声データの圧縮や展開等で活躍するかも。
## 無線の種類
1. bluetooth
2. WiFi(IEEE802.11)
用途としては近距離のイメージなので、 bluetooth でよいのだが、ESP8266のおかげで WiFi のほうが安価かつ容易に通信できる。長距離且つ高速に通信可能になるため、デメリットとしては電力消費が大きいぐらいか。

# 参考情報
## アプリケーション・ノート
本家 ST micro Electronics のアプリケーションノートに、基板上の MEMS マイクロフォンとI2Sインターフェースを持つDACの使い方が書かれていた。
* [AN3998: PDM audio software decoding on STM32 microcontrollers](http://www.st.com/content/ccc/resource/technical/document/application_note/ca/18/be/bb/f8/53/47/a5/DM00040808.pdf/files/DM00040808.pdf/jcr:content/translations/en.DM00040808.pdf)
* [AN3997: Audio playback and recording using the STM32F4DISCOVERY](http://www.st.com/content/ccc/resource/technical/document/application_note/c7/2f/66/a5/cd/4c/4d/2a/DM00040802.pdf/files/DM00040802.pdf/jcr:content/translations/en.DM00040802.pdf)

また、音楽データを保持するための USBメモリの使い方については、次のアプリケーション・ノートが参考になる。
*　　[AN3990: Upgrading STM32F4DISCOVERY board firmware using a USB key](http://www.st.com/content/ccc/resource/technical/document/application_note/a3/a8/2d/d7/05/88/4f/ed/DM00039672.pdf/files/DM00039672.pdf/jcr:content/translations/en.DM00039672.pdf)

サンプルコードを探す。

Discovery にUSBメモリをさすときに必要なアダプタ。

[iBUFFALO USB(microB to A)変換アダプター ブラック BSMPC11C01BK](http://amzn.asia/3DV03Nf)

# ハードウェア構成
 * ストレージ
　　+ SDカード
 + USBメモリ
 * CPU
 * DAC
  + I2S インターフェース
 * アンプ
 * スピーカー
# 音声データフォーマット
* PCM raw 
* wav ファイル


　