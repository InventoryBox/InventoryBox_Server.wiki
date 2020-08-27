
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| PUT   | /auth/user/email-pw | 이메일 정보 변경|

<br/>
<img src="https://github.com/InventoryBox/InventoryBox_Server/blob/master/img/home_and_menu.png" width="300"/>
<br/><br/>


### ㅤ
## Request Header

```json
{
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}
```

### ㅤ
## Request Body

```json
{
        "updatedEmail":"test@gmail.com",
        "updatedPassword":"testPw"
}
```

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "이메일 패스워드 업데이트 성공",
    "data": {
        "result": true
    }
}
```

#### ㅤ
### < Fail >

- 유저 인덱스 오류

```json
{
    "status": 400,
    "success": false,
    "message": "유저 인덱스가 올바르지 않습니다"
}
```


- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

- 내부 서버 오류

```json
{
    "status": 500,
    "success": false,
    "message": "내부 서버 오류"
}
```