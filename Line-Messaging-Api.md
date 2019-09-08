# 概要
    Webhook URL(heroku)にテキストデータを送ると、Botが家電のコントローラーとなるボタンを返してくれる。
    そのボタンで分岐し、家電操作のデータを受け取り、処理を行う。
    ※ラインのボタンのactionはpostbackにしているためボタンのみ操作可能にした。
    
# 流れ
1. メインメニュー <br>
　　メニューをメッセージから送るとメインメニューが表示される。

　　index.pyにgetで {'manipulateId': 0} を送り、status.jsonを更新<br>

　　『メインメニュー』<br>
　　　・家電操作　・・・　『2. 家電操作画面』を返す <br>
　　　・状態確認　・・・　『3. 状態表示画面』へ。status等を取得し、表示する画面を返す <br><br>

2. 操作する家電を選ぶ画面　<br>
　　家電一覧が表示される。<br><br>
　　家電を選び操作ボタンを押すと、<br>
　　次に表示する 『4. 家電操作画面』に選んだ家電のIDを渡して、表示する。 <br><br>

3. 状態表示画面　<br>
　　status.jsonを参照し、フレックスメッセージ等で返す。 <br><br>

4. 家電操作画面　<br>
　　3つのボタンから操作項目を選ぶ。 <br><br>

　　『4. 家電操作画面』 <br>
　　　・電源ON ・・・　『5. 電源ONにする処理』 <br>
　　　・電源OFF ・・・　『6. 電源OFFにする処理』 <br>
　　　・タイマー　・・・　『7. タイマー設定画面を返す』 <br>
　　　・温度設定　・・・　未実装。

5. 電源をONにする処理 <br>
　　requests.getで {kadenId: 操作対象} {manipulateId: 1} を渡す。<br><br>

6. 電源をOFFにする処理 <br>
　　requests.getで {kadenId: 操作対象} {manipulateId: 2} を渡す。<br><br>

7. タイマー設定画面 <br>
　　選んだ家電に対して、タイマー設定をする。<br>
　　
　　『7. タイマー設定画面』 <br>
　　・入　・・・　index.pyにgetで kadenId、timer_datetime、timer_manipulateIdを送る。<br>
　　・切　・・・　index.pyにgetで kadenId、timer_datetime、timer_manipulateIdを送る。<br>
　　※timer_datetimeは「2019-09-08T11:00」といった形式。<br>
　　※timer_manipulateIdは、1=タイマーON 2=タイマーOFF<br>