# Budget
> **POST** http://localhost:8088/budget
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "travelId": "1",
    "exchangeInfo": "30ssss"
}
```

> **PUT** http://localhost:8088/budget
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "exchangeInfo": "30ssss"
}
```

> **DELETE** http://localhost:8088/budget
```json
**Headers**
Authorization      Bearer <JWT KEY>
**Body**
{
    "deleted": true
}
```

> **GET** http://localhost:8088/budget?travelId=1
```json
**Headers**
Authorization      Bearer <JWT KEY>
```
by kyuli