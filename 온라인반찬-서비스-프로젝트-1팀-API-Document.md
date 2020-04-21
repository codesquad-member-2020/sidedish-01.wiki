# Side-Dish-1 API
## Mockup API URL
| URL                        | 메소드 | 설명                        | 응답코드 |
|----------------------------|-----|---------------------------|------|
| /api/collection            | GET | 전체 URL 반환              | 200  |
| /api/best                  | GET | 베스트 반찬 전체 반환              | 200  |
| /api/best/{category_id}    | GET | 베스트 반찬 개별 반환              | 200  |
| /api/main                  | GET | 든든한 반찬 전체 반환              | 200  |
| /api/main/{detail_hash}    | GET | 든든한 반찬 개별 반환              | 200  |
| /api/soup                  | GET | 국물 요리 전체 반환               | 200  |
| /api/soup/{detail_hash}    | GET | 국물 요리 개별 반환               | 200  |
| /api/side                  | GET | 밑반찬 전체 반환                 | 200  |
| /api/side/{detail_hash}    | GET | 밑반찬 개별 반환                 | 200  |
| /api/detail/{hash}         | GET | hash 값에 따라 개별 반찬 상세페이지 반환 | 200  |
| /api/autocomplete/{query} | GET | query 값에 따라 검색 자동완성 반환    | 200  |

## Detail_Hash list
| 베스트 반찬   |                              |
|----------|------------------------------|
| 17011200 | 할인특가세트상품                     |
| 17011000 | 풍성한고기반찬                      |
| 17010200 | 편리한반찬세트                      |
| 17010300 | 간편한 덮밥요리                     |
| 17011400 | 우리아이영양반찬                     |
| 든든한 반찬   |                              |
| HBDEF    | [미노리키친] 규동 250g              |
| HDF73    | [빅마마의밥친구] 아삭 고소한 연근고기조림 250g |
| HF778    | [소중한식사] 골뱅이무침 195g           |
| HFB53    | [옹가솜씨] 꽁치간장조림 240g           |
| H077F    | [마더앤찬] 코다리구이 320g            |
| H4665    | [남도애꽃] 반건조 문어조림 120g         |
| H1AA9    | [마샐미디쉬] 매콤마늘쫑 해산물볶음 180g     |
| HEDFB    | [빅마마의밥친구] 비빔오징어 150g         |
| 국물 요리    |                              |
| H72C3    | [수하동] 특곰탕 850g               |
| HA6EE    | [빅마마의밥친구] 된장찌개 900g          |
| H8CD0    | [탐나는밥상] 동태탕 1000g            |
| HE2E9    | [국물닷컴] 치즈부대찌개 600g           |
| HAA47    | [집밥의완성] 스키야키 1.5kg (2~3인분)   |
| H3254    | [새로미부산어묵] 프리미엄 어묵탕세트         |
| H26C7    | [모이세] 육개장 1팩(600g)           |
| HFFF9    | [마더앤찬] 명란감자국 630ml           |
| 밑반찬      |                              |
| HBBCC    | [마샐미디쉬] 유자소스 연근무침 250g       |
| H1939    | [동네부엌] 쇠고기야채장조림 200g         |
| H8EA5    | [소중한식사] 도라지초무침 150g          |
| H602F    | [미노리키친] 일본식 우엉조림(킨피라고보) 80g  |
| H9F0B    | [빅마마의밥친구] 갈치포무침 150g         |
| H0FC6    | [마더앤찬] 명란치즈계란말이 230g         |
| HCCFE    | [옹가솜씨] 달걀곤약조림 330g           |
| HB9C1    | [너의반찬] 미소된장 고추무침 200g        |

※ 음식 사진을 제공하지 않는 반찬이 있다

## Request & Response
* [Mock API URL 정보](https://docs.google.com/spreadsheets/d/17oBM74XKAAJdk0NhxQp54gz19tC-P-DY_K3KOiR5GjE/edit#gid=0)
* [API Request & Reponse](https://github.com/codesquad-member-2020/sidedish-01/wiki/API-Request-&-Reponse)
* [반찬서비스 Mock API 데이터형태](https://docs.google.com/spreadsheets/d/17oBM74XKAAJdk0NhxQp54gz19tC-P-DY_K3KOiR5GjE/edit#gid=0)

## Data Information
* [Data Information](https://github.com/codesquad-member-2020/sidedish-01/wiki/Data-Infomation)