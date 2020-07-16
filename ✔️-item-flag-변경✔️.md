### Request Parmams

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| PUT | /item/flag/:itemIdx| 발주 메모 정보 입력|

<br/>
<img src="https://github.com/InventoryBox/InventoryBox_Server/blob/master/img/home_bottom_and.png" width="300"/>
<br/><br/>

## Request 

### Header

```json
{
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}
```

### Body

```json
{
    "flag" : 0
}
```

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "flag 넣기 성공",
    "data": {
        "result": [
            {
                "itemIdx": 2,
                "flag": 1
            }
        ]
    }
}
```

* ex) {{EIP}}/item/flag/2<br>
flag 값이 0일땐 1, 1일땐 0으로 바뀜


#### ㅤ
### < Fail >

- null value

```json
{
    "status": 400,
    "success": false,
    "message": "itemIdx가 없습니다."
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