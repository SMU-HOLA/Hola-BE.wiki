- URI : /district/{districtId} 
- 기능 : 특정 지역구 정보 및 해당 지역구 내 행정동 List 정보 조회 
- method : get 
- 요청값 : params (int) - districtId(지역구ID) 
  - districtId 
     |districtId| districtName|
     |--| --|
     |1|강남구|
     |2|강동구|
     |3|강북구|
     |4|강서구|
     |5|관악구|
     |6|광진구|
     |7|구로구|
     |8|금천구|
     |9|노원구|
     |10|도봉구|
     |11|동대문구|
     |12|동작구|
     |13|마포구|
     |14|서대문구|
     |15|서초구|
     |16|성동구|
     |17|성북구|
     |18|송파구|
     |19|양천구|
     |20|영등포구|
     |21|용산구|
     |22|은평구|
     |23|종로구| 
     |24|중구|
     |25|중랑구|

- content-type : application/x-www-form-urlencoded
- success response Message : 
```
{
    "id": 1,
    "name": "종로구",
    "totalScore": 97.0,
    "welfare": 91.2,
    "medical": 89.0,
    "activity": 88.0,
    "transport": 100.0,
    "convenience": 96.0,
    "culture": 90.0,
    "greenery": 88.0,
    "dongList": [
        {
            "id": 1,
            "name": "창신3동",
            "totalScore": 92.0,
            "welfare": 89.0,
            "medical": 96.0,
            "activity": 78.0,
            "transport": 88.0,
            "convenience": 94.0,
            "culture": 83.0,
            "greenery": 98.0,
        },
        {
            "id": 2,
            "name": "창신1동",
            "totalScore": 87.0,
            "welfare": 86.0,
            "medical": 89.0,
            "activity": 88.0,
            "transport": 90.0,
            "convenience": 92.0,
            "culture": 85.0,
            "greenery": 92.0,
        }
    ]
}
```
<img width="987" alt="image" src="https://user-images.githubusercontent.com/27190617/171591050-46f9ce64-014b-4b72-bce5-6eb82b223a62.png">
