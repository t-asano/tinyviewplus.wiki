# PIDFlight Lapの評価

VTXの電波を使用した安価なラップシステム [PIDFlight Lap](https://www.pidflight.com/pidflight-lap/)
を試す。各種セットアップ作業やアプリの実行には、MacBook Pro(High Sierra)を使用する。

## 1. 計測デバイスの製作

[公式サイトの情報](https://www.pidflight.com/pidflight-lap/build-your-own/)を参考に、VTXラップ計測デバイスを製作する。

### 必要な物

追加で購入する物は以下のとおり。

|品名|役割|参考価格|
|---|---|--:|
| [Arduino Nano互換機](https://www.amazon.co.jp/dp/B01F741W6O/) | ラップ計測 | 400円 |
| [RX5808モジュール](https://www.banggood.com/ja/FPV-5_8G-Wireless-Audio-Video-Receiving-Module-RX5808-p-84775.html) | VTX信号の受信 | 1,010円 |
| USB miniBケーブル | 計測デバイスの接続 | 110円 |
| [ブレッドボード](https://www.marutsu.co.jp/pc/i/110694/) | 回路の構成 | 420円 |
| [1/4Wカーボン抵抗1kΩ](https://www.marutsu.co.jp/GoodsDetail.jsp?q=C041K00JT&salesGoodsCode=107022) | 回路の構成 | 120円 | 
| [ジャンパワイヤー](https://www.switch-science.com/catalog/314/) | 回路の構成 | 270円 |

参考価格の合計は2,330円。オプション扱いの無線通信モジュールやブザーは使用しない。抵抗は3個あれば良いが、100個単位で販売されている場合が多い。

### ファームウェアの書き込み

ArduinoにPIDFlight Lapの公式ファームウェアを書き込む。

Arduino互換機に、USBシリアル変換チップとしてCH340Gが搭載されている場合は、事前に[CH340/CH341ドライバーMac用](http://www.wch.cn/download/CH341SER_MAC_ZIP.html)をインストールしておく。

ファームウェアは2.7.0を使用。これは[公式サイト](https://www.pidflight.com/pidflight-lap/build-your-own/)からダウンロードできる。ファームウェアの書き込みには、Arduino IDEに同梱されるavrdudeコマンドを使用する。実行例は以下のとおり。

```bash
$ cd /Applications/Arduino.app/Contents/Java/hardware/tools/avr
$ cp ~/Downloads/pidflightlap_2.7.0_PDFL/pidflightlap_2.7.0_PDFL.hex .
$
$ ./bin/avrdude -C etc/avrdude.conf -U flash:w:pidflightlap_2.7.0_PDFL.hex:i \
-e -p atmega328p -b 57600 -c arduino -P /dev/tty.wchusbserial14110
$
$ rm pidflightlap_2.7.0_PDFL.hex
```

### 回路の製作

公式サイトの[回路図(PDF)](https://www.pidflight.com/download/303/)や[動画](https://youtu.be/JMmCdtzB3pc)を参考に、回路を製作する。

今回は必要最小限の部品構成としているので、[動画の中で表示される回路図](https://youtu.be/JMmCdtzB3pc?t=21s)と同じ構成となる。

![device01](img/pfl_device_01.jpg)

## 2. 公式アプリでの動作確認

### アプリのインストール

[公式サイト](https://www.pidflight.com/pidflight-lap/)よりmacOS用のアプリ(GUI)2.0.4をダウンロードし、インストールする。(Chrome App版でも動作や外観はほとんど同じようである)

### デバイスの動作確認

MacBookと計測デバイスをUSBケーブルで接続、アプリを起動し、Arduinoのシリアルポートを選択しConnectすると、「Devices」の画面が表示される。

PIDFlight Lapでは、一つの物理デバイスに複数の仮想デバイスを収容し、複数の周波数の計測が可能となっている。下の図の例では5705, 5740, 5800Mhzの3つの周波数を設定している。
![app01](img/pfl_app_01.png)
「RSSI」の画面では、RSSI(受信信号強度)の変化をグラフで確認できる。例えば、5705Mhzで送信するVTXの電源を一瞬投入すると、下の図のように、Device 2(5740Mhz)のRSSIのみが一瞬上昇することが確認できる。
![app02](img/pfl_app_02.png)
RSSIのthreshold(しきい値)は、デフォルトで200となっている。この場合、RSSIが200を超えて再び200を下回るまでの区間を対象として、RSSIのピーク(=ドローンが最も近づいた)のタイミングで、ラップを記録するものと想像できる。

### ラップ計測

未確認

以上