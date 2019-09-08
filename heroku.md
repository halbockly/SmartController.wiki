# 概要
LINEからメッセージを受け取り、index.pyに渡すステータス詳細。
操作の流れはmessaging apiに記載してある。 <br><br>

# データ型
- kadenId = str 

   1~

- manipulateId = int

   0 = getStatus
   1 = power_on
   2 = power_off
   3 = timer_on
   4 = timer_off

- timer_datetime = str



# メニュー表示と同時にステータス取得→status.json更新


```py
# index.pyで受け取るURL。ngrokで指定されたURL
target_url = ''

requests.get(
    target_url = '',
    params={
        'manipulateId': 0
    }
)

```

# 電源ON,OFF
```py
target_url = ''

requests.get(
    target_url = '',
    params={
        'kadenId': kadenId,
        'manipulateId': 1 (or 2)
    }
)

```

# タイマーON,OFF
```py
target_url = ''

requests.get(
    target_url = '',
    params={
        'kadenId': kadenId,
        'manipulateId': 3 (or 4),
        'timer_datetime': timer_datetime,
    }
)

```