# 概要
    ラズパイ + Bottle.py + ngrok + LINEを使ったスマートコントローラ。
    家電で使用するリモコンを統合し、LINE Botとの会話で家電を操作！

# 機能一覧
* スイッチ
    * LINEに命令を送信し、様々な家電のスイッチをON/OFFにする。
    * 事前に赤外線信号を学習させておくことで、様々な家電を操作可能に。

* タイマー
    * ONタイマーで、帰宅30分前にエアコンをON
    * OFFタイマーで、眠りについてからエアコンをOFF
    * 時間帯タイマーで、毎日の操作を自動化

# 現時点の連携イメージとか
* システム全体の連携
![](https://github.com/halbockly/SmartController/blob/master/wiki/images/全体イメージ.png)

* ラズパイ内の機能連携
![](https://github.com/halbockly/SmartController/blob/master/wiki/images/ラズパイ内.png)