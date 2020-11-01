# jphacks A_2016

- baseURL: [`https://a-2016-backend.herokuapp.com`](https://a-2016-backend.herokuapp.com)
- Content-Type: application/json
- とりあえず認証はなし

## POST /states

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

## GET /states

全てのデバイスの状態を取得

### Request

### Response

#### 正常系

```json
{
    states: [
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

## POST /items

アイテムを登録

### Request

```json
{
    "device_id": "5CDCD568",
    "item": "牛乳",
    "max": 1000,
    "min": 0
}
```

- max: 最大重量
- min: 最小重量

### Response

- Code: 201


# heroku Postgresql
```
Host
ec2-52-44-235-121.compute-1.amazonaws.com

Database
dfhpgaiteuvqjg

User
jafguamldhgflg

Port
5432

Password
ad6581f7a1ff9b9c3b99ce09b9f09026bf38972b666a5cb38249e7fe9c71962a

URI
postgres://jafguamldhgflg:ad6581f7a1ff9b9c3b99ce09b9f09026bf38972b666a5cb38249e7fe9c71962a@ec2-52-44-235-121.compute-1.amazonaws.com:5432/dfhpgaiteuvqjg

Heroku CLI
heroku pg:psql postgresql-contoured-46708 --app jphacksredis
```

# ~~redisDB~~
- ~~URI:`redis://h:pb15286d9ab35e7345856cd79cf2e8962e34ad1a4ea156c41a6966864334950e2@ec2-54-158-28-38.compute-1.amazonaws.com:27539`~~

~~hash型、とりあえず`userid`=0を使用~~
```
user:{userid}
    deviceid:{deviceid}
    0devicenum:{num}
    0itemname:{name}
    0itemmax:{max weight}
    0itemmin:{min weight}
    0itemcur:{current weight}
    0itemcur:{current weight}
    0itemexp:{unix time} 
```