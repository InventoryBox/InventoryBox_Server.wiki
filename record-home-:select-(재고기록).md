### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /record/home/:select/:date | 재고기록(홈)|

select [0-전체,]

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
  "status" : 200,
  "success" : true,
  "message : ,
  "data" : [
        {
          "itemIdx" : ,
          "name" : ,
          "alarmCnt" : ,
          "memoCnt" : ,
          "presentCnt" : 
        },
        {
          "itemIdx" : ,
          "name" : ,
          "alarmCnt" : ,
          "memoCnt" : ,
          "presentCnt" : 
        }
     ]
}
```

#### ㅤ
## Response

### < Success >
```json
{

}
```

#### ㅤ
### < Fail >


- 데이터 누락 
```json
{

}
```
### ㅤ
### ㅤ