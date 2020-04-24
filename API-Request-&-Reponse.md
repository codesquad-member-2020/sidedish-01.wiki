
API REQUEST 보내실 곳 
----

0. http://15.164.230.70/api/urls               : 3가지 카테고리를 반환하는 url 주소를 가진 List<String> 반환
1. http://15.164.230.70/api/categories/1       : main 카테고리 반환     
2. http://15.164.230.70/api/categories/2       : soup 카테고리 반환
3. http://15.164.230.70/api/categories/3       : side 카테고리 반환
4. http://15.164.230.70/api/banchans/1         : 1번 반찬 상세정보 반환

     ~   http://15.164.230.70/api/banchans/24  : 반찬은 24번까지 있습니다.

참고사항

- thumbs 이미지와 details 를 수정하였습니다.
- badges 와 delivery_types 가 null 이면 에러가 생겨서 모든 반찬이 뱃지와 배송 타입을 가지고 있습니다.
- delivery type 은 2가지이고 띄어쓰기 없이 스트링입니다.
    - "새벽배송", "전국택배"
- 뱃지의 종류는 2가지이고 띄어쓰기 없이 스트링입니다.
    - "이벤트특가", "론칭특가", 
- api 요청하는데 필요한 url들을 리턴하는 api 를 추가하였습니다.
- banchanDetail 의 normal_price 와 sale_price 를 int 로 수정하였습니다.

## GET / (전체 URL 반환)

### RESPONSE
- 성공 응답코드 200

```JSON
{
	"status":"SUCCESS",
	"data":[
		"http://15.164.230.70/api/categories/1",
		"http://15.164.230.70/api/categories/2",
		"http://15.164.230.70/api/categories/3"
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
	"status":"SUCCESS",
	"data":{
		"category_id":1,
		"category_name":"든든한 반찬",
		"category_description":"젤로의 든든한 반찬",
		"banchans":[
			{
				"banchan_id":1,
				"image":"http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
				"delivery_types":[
					"새벽배송",
					"전국택배"
				],
				"title":"[미노리키친] 규동 250g",
				"description":"일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
				"normal_price":6500,
				"sale_price":6000,
				"badges":[
					"이벤트특가",
					"론칭특가"
				]
			},
			{
				"banchan_id":2,
				"image":"http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
				"delivery_types":[
					"새벽배송",
					"전국택배"
				],
				"title":"[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
				"description":"편식하는 아이도 좋아하는 건강한 연근조림",
				"normal_price":5500,
				"sale_price":4000,
				"badges":[
					"이벤트특가",
					"론칭특가"
				]
			},
			{
				"banchan_id":3,
				"image":"http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
				"delivery_types":[
					"새벽배송",
					"전국택배"
				],
				"title":"[소중한식사] 골뱅이무침 195g",
				"description":"매콤새콤달콤, 반찬으로도 안주로도 좋은",
				"normal_price":7000,
				"sale_price":6400,
				"badges":[
					"이벤트특가",
					"론칭특가"
				]
			},
			{
				"banchan_id":8,
				"image":"http://public.codesquad.kr/jk/storeapp/data/bc3b777115e8377a48c7bd762fe5fdc9.jpg",
				"delivery_types":[
					"새벽배송",
					"전국택배"
				],
				"title":"[빅마마의밥친구] 비빔오징어 150g",
				"description":"달콤한 신야초발효액이 포인트!",
				"normal_price":5500,
				"sale_price":5000,
				"badges":[
					"이벤트특가",
					"론칭특가"
				]
			}
		]
	}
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
    "normal_price":          Integer
    "sale_price":            Integer Nullable
    "badges":                 List<String>
]

```


## GET /api/categories/{category_id}/banchans/{banchan_id} (반찬 상세 페이지)
ex) api/categories/1/banchans/1

### RESPONSE
```java
{
	"status":"SUCCESS",
	"data":{
		"banchan_id":1,
		"main_image":"http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
		"thumb_images":[
			"http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
			"http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/6ef14155afc5b47e8c9efd762f7a6096.jpg",
			"http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/8744504ff3bc315f901dca1f26fe63a1.jpg",
			"http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/e30bd6de9340fc05db3cd1d1329b2c56.jpg"
		],
		"description":"일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
		"point":"52원",
		"delivery_info":"서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [월 · 화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
		"delivery_fee":"2,500원 (40,000원 이상 구매 시 무료)",
		"sale_price":6500,
		"normal_price":7000,
		"detail_images":[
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
"sale_price"      Integer Nullable
"normal_price"    Integer
"detail_images"   List<String>
```

#### 참고 사항
- sale 하지 않는 상품이어도 sale_price 항목은 존재하고 null 값으로 리턴
- badge가 없는 상품도 json 항목에 포함시키고 빈 array를 리턴