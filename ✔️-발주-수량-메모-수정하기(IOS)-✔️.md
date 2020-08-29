# CREATE


| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| PUT | /item/order/memo/ios| 발주 메모 정보 입력|

<br/>
<img src="https://github.com/InventoryBox/InventoryBox_Server/blob/develop/img/develop_home_and_auth/home_fix_memoCnt.png" width="300"/>
<br/><br/>

## Request Header

```json
{
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}
```

## Request Body

```json
{
    "itemInfo": [
        {
            "itemIdx": 2,
            "memoCnt": 3
        },
        {
            "itemIdx": 3,
            "memoCnt": 1
        }
    ]
}
```
* item-name 입력


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "재고 메모 업데이트 성공"
}
```

#### ㅤ
### < Fail >


- userIdx 오류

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
    "message": "필요한 값이 없습니다"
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