# Login API

## login
> **POST** http://localhost:8088/api/v2/auth/join
```json
**Body**
{
    "email": "js@naver.com",
    "name": "kyuli",
    "password": "0000",
    "phone": "2007-12-03T10:15:30",
    "address": "2007-12-03T10:15:30",
    "gender": "s",
    "birthday":  "2007-12-03"
}
```

> **GET** http://localhost:8088/api/v2/auth/login
```json
**Headers**
X-USER-EMAIL         js@naver.com
X-USER-PASSWORD      0000
```

## Travel
> **POST** http://localhost:8088/travel
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "title": "놀자",
    "place": "jinju",
    "memo": "memo",
    "timeDiff": "2007-12-03T10:15:30+01:00",
    "startDate": "2007-12-03T10:15:30",
    "endDate": "2007-12-03T10:15:30",
    "isDelete": false
}
```

> **PUST** http://localhost:8088/travel
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "id": 1,
    "title": "규리리릴",
    "place": "jinsju",
    "memo": "memo",
    "timeDiff": "2007-12-03T10:15:30+01:00",
    "startDate": "2007-12-03T10:15:30",
    "endDate": "2007-12-03T10:15:30",
    "isDelete": false
}
```

> **DELETE** http://localhost:8088/travel
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "id": 1,
    "deleted": true
}
```

> **GET** http://localhost:8088/travel?travelId=1
```json
**Headers**
Authorization      Bearer <JWT KEY>
```
> **GET** http://localhost:8088/travels?offset=0&count=10
```json
**Headers**
Authorization      Bearer <JWT KEY>
```


## Plan
> **POST** http://localhost:8088/plan
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "travelId": "1",
    "time": "2007-12-03T10:15:30",
    "memo": "memo",
    "linkTo": "http://",
    "isDelete": false
}
```

> **PUT** http://localhost:8088/plan
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "id": "1",
    "travelId": "1",
    "time": "2007-12-03T10:15:30",
    "memo": "edit1",
    "linkTo": "http://",
    "isDelete": false
}
```

> **DELETE** http://localhost:8088/plan
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "id": "1",
    "travelId": "1",
    "deleted": true
}
```

> **GET** http://localhost:8088/plan?travelId=1
```json
**Headers**
Authorization      Bearer <JWT KEY>
```

## Budget
> **POST** http://localhost:8088/budget
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "travelId": "1",
    "time": "2007-12-03T10:15:30",
    "memo": "memo",
    "linkTo": "http://",
    "isDelete": false
}
```

> **PUT** http://localhost:8088/budget
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "id": "1",
    "travelId": "1",
    "time": "2007-12-03T10:15:30",
    "memo": "edit1",
    "linkTo": "http://",
    "isDelete": false
}
```

> **DELETE** http://localhost:8088/budget
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "id": "1",
    "travelId": "1",
    "deleted": true
}
```

> **GET** hhttp://localhost:8088/budget?travelId=1
```json
**Headers**
Authorization      Bearer <JWT KEY>
```
