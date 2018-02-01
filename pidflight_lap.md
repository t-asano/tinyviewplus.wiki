# PIDFlight Lapの評価

VTXの電波を使用した安価なラップシステム[PIDFlight Lap](https://www.pidflight.com/pidflight-lap/)
を試す。

## 1. 計測デバイスの製作

[公式サイトの情報](https://www.pidflight.com/pidflight-lap/build-your-own/)を参考に、VTXラップ計測デバイスを製作する。

### 必要な物

MacBook Pro(High Sierra 10.13.3)を使用し、計測デバイスとの接続やアプリの実行を行う。追加で購入する物は以下のとおり。

|品名|役割|参考価格|
|---|---|--:|
| [Arduino Nano互換機](https://www.amazon.co.jp/dp/B01F741W6O/) | ラップ計測 | 400円 |
| [RX5808モジュール](https://www.banggood.com/ja/FPV-5_8G-Wireless-Audio-Video-Receiving-Module-RX5808-p-84775.html) | VTX信号の受信 | 1,000円 |
| USB miniBケーブル | 計測デバイスの接続 | 110円 |
| [ブレッドボード](https://www.marutsu.co.jp/pc/i/110694/) | 回路の構成 | 420円 |
| [1/4Wカーボン抵抗1kΩ](https://www.marutsu.co.jp/GoodsDetail.jsp?q=C041K00JT&salesGoodsCode=107022) | 回路の構成 | 120円 | 
| ジャンパワイヤー | 回路の構成 | 300円 |

参考価格の合計は2,350円。コストを抑えるために、Arduino Nanoは互換機を使用、オプションの無線通信モジュールやブザーは省略している。抵抗は3個あれば良いが、100個セットでの購入となった。

### ファームウェアの書き込み

ArduinoにPIDFlight Lapの公式ファームウェアを書き込む。

Arduino互換機に、USBシリアル変換チップとしてCH340Gが搭載されている場合は、事前に[CH340/CH341ドライバーMac用](http://www.wch.cn/download/CH341SER_MAC_ZIP.html)をインストールしておく。

ファームウェアは2.7.0を使用。これは[公式サイト](https://www.pidflight.com/pidflight-lap/build-your-own/)からダウンロードできる。ファームウェアの書き込みは、Arduino IDEに同梱されるavrdudeコマンドで実行する。実行例は以下のとおり。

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

公式サイトの[回路図(PDF)](https://www.pidflight.com/download/303/)や[動画](https://youtu.be/JMmCdtzB3pc)を参考に、回路を製作する。今回は必要最小限の部品構成としているので、[動画の中で表示される回路図](https://youtu.be/JMmCdtzB3pc?t=21s)と同じ構成となる。

## 2. 公式アプリでのラップ計測

![Screen01](img/pfl_app_01.png)

![Screen01](img/pfl_app_01.png)

以上