# JPHacks A_2016

- 😘フロントエンド！→ [`https://objective-ptolemy-33394b.netlify.app/`](https://objective-ptolemy-33394b.netlify.app/)
- 📔ガイドライン → [`https://jphacks.github.io/2020-guideline/`](https://jphacks.github.io/2020-guideline/)
- バックエンドbaseURL: [`https://a-2016-backend.herokuapp.com`](https://a-2016-backend.herokuapp.com)
- Content-Type: `application/json`
- とりあえず認証はなし

#### デモ用のデバイス一覧 (デモデバイスの削除・名前変更はできません)
```
デモ機: 5CDCD561, ~2000
mock0: ab568461, ~300
mock1: b8f6bc5d, ~500
mock2: dde4ff89, ~1040
mock3: e5181503, ~2000
```

<br>

#### エンドポイント一覧

<br>

## PUT /devices/weight

### Request

```json
{
    "device_id": "5CDCD567",
    "weight": 500
}
```

- device_id: デバイス固有のID
- weight: 重さ(g)

### Response

#### 正常系

- Code: 204

## GET /devices

全てのデバイスの状態を取得

### Request

### Response

#### 正常系

```json
{
    "devices": [
        {
            "device_id": "5CDCD567",
            "item": "牛乳",
            "weight": 500,
            "percentage": 52
        },
        {
            "device_id": "5CDCD568",
            "item": "コーヒー牛乳",
            "weight": 500,
            "percentage": 52
        }
    ]
}
```

## POST /devices

アイテムを登録

### Request

```json
{
    "device_id": "5CDCD568",
    "item": "牛乳",
    "max": 1000,
    "min": 0,
    "color": "#FF5733",
    "expiration_date": "2015-04-07T07:59:39.000Z" // ISO8601
}
```

- max: 最大重量
- min: 最小重量
- color: 色
- expiration_date: 賞味期限 or 消費期限

### Response

- Code: 201

## DELETE /devices/:deviceId

アイテムを削除

### Request

### Response

204 No Content
