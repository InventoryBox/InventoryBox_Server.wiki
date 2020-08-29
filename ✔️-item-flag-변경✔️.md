### Request Parmams

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| PUT | /item/flag/:itemIdx/:flag| 발주 메모 정보 입력|

<br/>
<img src="https://github.com/InventoryBox/InventoryBox_Server/blob/develop/img/develop_home_and_auth/home_flag.png" width="300"/>
<br/><br/>


* flag 값은 0 혹은 1
* 0 == false( unchecked ) , 1 == true ( checked )
* token 값은 필요하지 않음

## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "flag 업데이트 성공"
}
```

### < Fail >

- null value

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