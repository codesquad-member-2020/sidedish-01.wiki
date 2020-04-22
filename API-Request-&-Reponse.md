## GET /api/collection (전체 URL 반환)

### RESPONSE
- 성공 응답코드 200

```JSON
{
    "status" : "Success",
    "api" : [
	"localhost:8080/main",
	"localhost:8080/soup",
        "localhost:8080/side"
    ]
}
```

### Data Type
```
"status"    String
"api"       List<String>
```

## GET /api/categories/{category_id}

### RESPONSE
```JSON
{
    "status" : "Success",
    "category_id" : 1,
    "category_name" : "든든한 반찬",
    "category_description" : "푸짐하게 먹을 수 있는 든든한 반찬 ",
    "banchans" : [{
        "banchan_id": 1,
        "image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
        "alt": "[미노리키친] 규동 250g",
        "delivery_type": [
            "새벽배송",
            "전국택배"
        ],
        "title": "[미노리키친] 규동 250g",
        "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
        "normal_price": "6,500",
        "sale_price": "7,000원",
        "badge": [
            "이벤트특가"
        ]
    },
    {
        "banchan_id": 2,
        "image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
        "alt": "[미노리키친] 규동2 250g",
        "delivery_type": [
            "새벽배송",
            "전국택배"
        ],
        "title": "[미노리키친] 규동2 250g",
        "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥2",
        "normal_price": "6,500",
        "sale_price": "7,000원",
        "badge": [
            "이벤트특가"
        ]
       }
    ]
}
			
```

### Data Type
```
*main/soup/side*

"category"                   String
"category_description"       String
"status"                     String
"banchan"                    List<banchan>
[
    "id":                    String
    "image":                 String
    "alt":                   String
    "delivery_type":         List<String>
    "title":                 String
    "description":           String
    "normal_price":          String
    "sale_price":            String Nullable
    "badge":                 List<String>
]

```


## GET /api/categories/{category_id}/banchans/{banchan_id} (반찬 상세 페이지)
ex) api/categories/1/banchans/1

### RESPONSE
```java
{
  "status" : "Success",
  "banchan_id": 1,
  "data": {
    "main_image": "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
    "thumb_images": [
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/6ef14155afc5b47e8c9efd762f7a6096.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/8744504ff3bc315f901dca1f26fe63a1.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/e30bd6de9340fc05db3cd1d1329b2c56.jpg"
    ],
    "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
    "point": "52원",
    "delivery_info": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [월 · 화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
    "delivery_fee": "2,500원 (40,000원 이상 구매 시 무료)",
    "sale_price" : "6,500원",
    "normal_price" "7,000원",
    "detail_images": [
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/9c2c53b40a11b79c90549a058c2da4b7.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/70b0c77d3ef5cdd6269588685bbefe43.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/72f1049b047f65f42a267d5bbd1e6204.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/768afd17faa8bf3461b8160ba0aa26bf.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/95816f09d3294641f2e0feacaa739991.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/2450219a4686d9d6d579fc04020929b4.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4971475295545ec336c9479fabb25364.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/a8c434715709fe855f3ea1554ec362b6.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/b2b3d0d2107ab91b16e0eb804cd84bc9.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/c0dd6887c9d9368604fc70d7fc3c4598.jpg"
    ]
  }
}
```

### DATA TYPE
- 성공 응답코드 200
```java
"status"          String
"detail_hash"     String
"status"          String
"top_image"       String
"thumb_images"    List<String>
"description"     String
"point"           String
"delivery_info"   String
"delivery_fee"    String
"sale_price"      String Nullable
"normal_price"    String
"detail_images"   List<String>
```
