# login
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

