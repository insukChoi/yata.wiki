# Plan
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

by kyuli
