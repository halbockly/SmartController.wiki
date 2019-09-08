# 概要
LINEから操作情報を受け取り、index.pyに渡すステータス詳細。
操作の流れはmessaging apiに記載してある。 <br><br><br>

## データ型
|kadenId|manipulateId|timer_datetime|
|:--:|:--:|:--:|
|str|int|str|
|1   |0 (ステータス取得)|2019-09-08T11:00 |
|2   |1 (電源ON)|2019-09-09T22:00  |
|3   |2 (電源OFF)|  |
|4   |3 (タイマーON)|  |
|5   |4 (タイマーOFF)|  |


- kadenIdは家電登録数で1から増えていく感じ
- timer_datetimeは 「年」-「月」-「日」T「時間」:「分」 という形式でindex.pyに渡す。

<br><br><br>

## メニュー表示と同時にステータス取得→status.json更新


```py
## index.pyで受け取るURL。ngrokで指定されたURL
target_url = ''

requests.get(
    target_url = '',
    params={
        'manipulateId': 0
    }
)

```

<br><br><br>

## 電源ON,OFF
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
<br><br><br>

## タイマーON,OFF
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

<br><br><br>