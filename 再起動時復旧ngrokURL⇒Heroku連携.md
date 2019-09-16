# 概要
 ngrokの再起動によって自動生成されたngrokのURLをHerokuに連携する。  
  
# 構成
## ラズパイ側  
### setNgrokUrlHeroku.py  
  機能
* ngrokのExeを起動する。
* ngrok.exe起動時に標準出力に出力されるURLを頑張って読み出す。
* 頑張って読み出したURLをHerokuのWebApiに送信する。

## クラウド層：Heroku側
### getNgrokUrlHeroku.py  
  機能
* setNgrokUrlHeroku.pyから受信したURLを
  HerokuのHeroku.pyから読み出せる位置に置く。
　この中にURLルーティングも持たせてHeroku.pyとは別ファイルで管理したい。（コンフリクト対策

## 課題 番号は優先度
### １.URLどこに置くか。  
  Python的にはIniファイルとかって読みやすいのかな。
  とっとと作ってHeroku.pyに連携する。
  ⇒作成した。

　　・置き場所  

　　　　プロジェクトのルート  
  　　　　　⇒Settings  
    　　　　　　⇒ngrokToHeroku.ini  

　　・読み出し側の実装サンプル
   ```py
import configparser

inifile = configparser.ConfigParser()
inifile.read("./settings/ngrokToHeroku.ini")
print(inifile.get("ngrok", "url"))
   ```
  
### ２. 標準出力からURL読み出す部分が「多分できる」のまま止まってる。  
　たぶんできるけどとっとと検証する。  
　⇒だいたい検証できた。  
　　テキスト読み出すよりRaspBian上で  
　　ngrok.exeを叩いて標準出力拾う方が  
　　方法が限られてて苦労した。  
　　実装はまだ
  
### ３. Heroku上にコントローラー二つ持たせられるかなどよくわかってない。  
  近日中にHerokuのテスト環境を作って検証する。
