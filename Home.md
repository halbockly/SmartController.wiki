# 概要
    ラズパイ + Bottle.py + ngrok + LINEを使ったスマートコントローラ。
    家電で使用するリモコンを統合し、LINE Botとの会話で家電を操作！
<table border="0"><tr>
 <td><img src="https://github.com/halbockly/SmartController/blob/master/wiki/images/image.png"></td>
 <td>←スマートコントローラはこちらから。<br>
     LINEアプリのホーム⇒友達追加（画面右上の人型アイコン）⇒QRコードで読み取り！</td>
</tr></table>

# 機能一覧
* ステータス確認
    * 様々な家電の現在の状態を確認する。

* スイッチ
    * ON/OFF
        * 事前に赤外線信号を学習させておくことで、様々な家電を操作可能に。
        * LINEから命令を送信し、様々な家電のスイッチをON/OFFにする。
   
    * タイマー
        * ONタイマーで、帰宅30分前にエアコンをON
        * OFFタイマーで、眠りについてからエアコンをOFF
        * 時間帯タイマーで、毎日の操作を自動化

# 現時点のシステム構成
* システム全体の連携
![](https://github.com/halbockly/SmartController/blob/master/wiki/images/全体イメージ.png)

* ラズパイ内Webアプリケーション部分の機能連携
![](https://github.com/halbockly/SmartController/blob/master/wiki/images/ラズパイ内.png)

# Python3必要ライブラリまとめ　（2020/2/16追加
ライブラリインストールコマンド  
`$ pip3 install ライブラリ名`

* bottle : Webフレームワーク
* python-crontab : timer.pyで使用するcron(スケジューラ)の制御ライブラリ
* adrsirlib :赤外線基盤の制御ライブラリ (physicalフォルダの中に直置き  
* smbus ：ラズベリーパイのピン制御用ライブラリ（インストール方法は下記のURLを参照  
https://hatobus.hatenablog.jp/entry/2017/08/02/215135


# 現在の担当振り
* コントローラ index.py  
担当：前田

* スイッチ機能 switch.py  
担当：菊池

* タイマー機能 timer.py  
担当：菊池

* ステータス管理 status.py  
担当：菊池

* リモコン基盤操作 remoteController.py  
担当：今田

* LINE→heroku連携 Line Message API 　とLINEからの操作命令をラズパイへ送信  
担当：溜渕

* 再起動復旧用のデーモン  
担当：葛西

* 管理画面 smartcontroller_Admin  
担当：毛利

* 再起動時復旧時のngrok→heroku連携
   * ラズパイ側  
　　担当：(今田)  
   * heroku側  
　　担当：(今田)  
