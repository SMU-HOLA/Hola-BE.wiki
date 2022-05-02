### URI : /main 
- 기능 : 메인화면 내 랭킹 정보 조회 
  - 지역구별 종합 점수 랭킹 
  - 행정동별 종합 점수 랭킹 
  - 행정동별 부동산 관심 매물량 랭킹
  - 인기 부동산 매물 랭킹 
- method : GET 
- request type : params 
- content-type : application/x-www-form-urlencoded
- parameter : X 


- success response message : 
```
{
    "district-total": [
        {
            "type": "DISTRICT",
            "id": 1,
            "name": "종로구",
            "score": 97.0
        },
        {
            "type": "DISTRICT",
            "id": 3,
            "name": "용산구",
            "score": 95.0
        },
        {
            "type": "DISTRICT",
            "id": 2,
            "name": "중구",
            "score": 94.0
        },
        {
            "type": "DISTRICT",
            "id": 4,
            "name": "성동구",
            "score": 92.0
        },
        {
            "type": "DISTRICT",
            "id": 5,
            "name": "광진구",
            "score": 90.0
        }
    ],
    "dong-total": [
        {
            "type": "DONG",
            "id": 1,
            "name": "창신3동",
            "score": 92.0
        },
        {
            "type": "DONG",
            "id": 2,
            "name": "창신1동",
            "score": 87.0
        }
    ]
}
```

