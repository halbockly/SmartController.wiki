# 概要
グローバルネットワークに公開できないWebアプリケーションのWebサーバーを代行してくれるサービス(踏み台)。
LINEは公開されているWebアプリケーションとしか連携できないが、  
今回RaspBerryPiをネットワークに公開できないため、ngrokを踏み台にして公開します。


# Information
    URL : https://ngrok.com/
    User : hmohri
    Email : hmohri@anvil.ne.jp
    Auth Token : https://dashboard.ngrok.com/auth

# 手順
1. Sign Up
2. Download ngrok (Linux ARM)
3. Unzip to install
4. Connect
`$ ./ngrok authtoken *************`
5. Start
`$ ./ngrok http 80`

### 問題点
・無料プランだとURL固定されずngrokのアプリを再起動するたびにURLが変わります。
その為、LINEから直でngrokに連携する場合、再起動の度にLINEに連携先のURLを設定しなおす必要があります。
（たぶん自動での連携先切り替えはできない。

### 解決策⇒間にHeroku(URL固定)を挟む
 LINEはURL固定のHerokuへ連携し、Herokuからngrokに連携させます。  
 HerokuはWebアプリケーションをデプロイする為のサーバーを提供してくれるサービスで、  
 そのWebアプリにngrokの接続先URLを変更する為の機能を持たせる事で対応します。

※ngrokのURLの取得方法について
  ngrokのアプリケーションを起動する際に表示されるURLを読み取ることで対応します。
　`$ ./ngrok http 80 -log=stdout`で画面表示内容を標準出力に落とせるのでこれ読み取ります。

### 標準出力に出力される内容。
     INFO[08-31|21:07:15] open config file                         
     t=2019-08-31T21:07:15+0900 lvl=info msg="starting web service" obj=web addr=127.0.0.1:4040
     t=2019-08-31T21:07:16+0900 lvl=info msg="tunnel session started" obj=tunnels.session
     t=2019-08-31T21:07:16+0900 lvl=info msg="client session established" obj=csess id=cf27aba4394d
     t=2019-08-31T21:07:17+0900 lvl=info msg="started tunnel" obj=tunnels name="command_line (http)"
     addr=http://localhost:80 url=http://9118a043.ngrok.io
     t=2019-08-31T21:07:17+0900 lvl=info msg="started tunnel" obj=tunnels name=command_line addr=http://localhost:80
     url=https://9118a043.ngrok.io
     t=2019-08-31T21:07:21+0900 lvl=info msg="received stop request" obj=app stopReq="{err:<nil> restart:false}"
     t=2019-08-31T21:07:21+0900 lvl=info msg="session closing" obj=tunnels.session err=nil
     t=2019-08-31T