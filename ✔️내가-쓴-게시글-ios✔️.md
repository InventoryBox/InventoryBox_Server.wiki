| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET | /auth/user/post/ios | 내가 쓴 게시글 가져오기|

<br/>
<img src="https://github.com/InventoryBox/InventoryBox_Server/blob/develop/img/develop_home_and_auth/hamburger_bar_myPost.png" width="300"/>
<br/><br/>

## Request Header

```json
{
    "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}
```

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "유저가 쓴 게시글 가져오기 성공",
    "data": {
        "result": [
            {
                "postIdx": 11,
                "productImg": "https://one0703.cafe24.com/IMG/08_Salad_box/01_Sald_201/CA/1_Sald_203-1_box.jpg",
                "productName": "녹차 티백",
                "expDate": "undefined",
                "coverPrice": 8320,
                "isSold": 1,
                "uploadDate": "2020.07.17 05:00:00"
            },
            {
                "postIdx": 12,
                "productImg": "https://sopt-26-ims.s3.ap-northeast-2.amazonaws.com/1598964645733.png",
                "productName": "정욱이네 러버덕이에요라라~~",
                "expDate": "undefined",
                "coverPrice": 3000,
                "isSold": 0,
                "uploadDate": "2020.08.30 23:28:08"
            },
            {
                "postIdx": 13,
                "productImg": "https://sopt-26-ims.s3.ap-northeast-2.amazonaws.com/1598965153172.105",
                "productName": "재고창고",
                "expDate": "",
                "coverPrice": 2000,
                "isSold": 1,
                "uploadDate": "2020.09.01 21:59:13"
            },
            {
                "postIdx": 14,
                "productImg": "https://sopt-26-ims.s3.ap-northeast-2.amazonaws.com/1598965436052.59",
                "productName": "ㅅㄹㅎ",
                "expDate": "",
                "coverPrice": 5000000,
                "isSold": 1,
                "uploadDate": "2020.09.01 22:03:56"
            },
            {
                "postIdx": 18,
                "productImg": "https://sopt-26-ims.s3.ap-northeast-2.amazonaws.com/1599064755666.106",
                "productName": "r",
                "expDate": null,
                "coverPrice": 2,
                "isSold": 0,
                "uploadDate": "2020.09.03 01:39:15"
            },
            {
                "postIdx": 21,
                "productImg": "https://sopt-26-ims.s3.ap-northeast-2.amazonaws.com/1599224217819.177",
                "productName": "귀여워성으니",
                "expDate": "2020.02.22",
                "coverPrice": 2000,
                "isSold": 0,
                "uploadDate": "2020.09.04 21:56:57"
            },
            {
                "postIdx": 22,
                "productImg": "https://sopt-26-ims.s3.ap-northeast-2.amazonaws.com/1599374124136.jpeg",
                "productName": "잘 올라가니?",
                "expDate": "2020.10.08",
                "coverPrice": 100,
                "isSold": 0,
                "uploadDate": "2020.09.06 15:35:25"
            },
            {
                "postIdx": 23,
                "productImg": "https://sopt-26-ims.s3.ap-northeast-2.amazonaws.com/1599374248770.jpeg",
                "productName": "꽃밭임",
                "expDate": "2020.07.08",
                "coverPrice": 111,
                "isSold": 1,
                "uploadDate": "2020.09.06 15:37:30"
            }
        ]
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

- 내부 서버 오류

```json
{
    "status": 500,
    "success": false,
    "message": "내부 서버 오류"
}
```