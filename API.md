# API URL

## 멤버	

| URL             | Method | 기능           |
| :-------------- | :----- | :------------- |
| /member/sign-up | POST   | 회원가입       |
| /member/login   | POST   | 로그인         |
| /member/reissue | GET    | 토큰 재발급    |
| /member/logout  | POST   | 로그아웃       |
| /member/info    | GET    | 개인 정보 조회 |
| /member/info    | PUT    | 개인 정보 수정 |



## 주문

| URL           | Method | 기능             |
| ------------- | ------ | ---------------- |
| /order/guest  | POST   | 비회원 주문      |
| /order/guest  | GET    | 비회원 주문 조회 |
| /order/member | POST   | 회원 주문        |
| /order/member | GET    | 회원 주문 조회   |
| /order/point  | POST   | 적립             |



## 상품

| URL                                                     | Method | 기능           |
| ------------------------------------------------------- | ------ | -------------- |
| /item?keyword=검색어&category=카테고리ID&order=정렬구분 | GET    | 상품 목록 조회 |
| /item/{item_rid}                                        | GET    | 상품 상세      |
| /item/{item_rid}/review                                 | GET    | 상품 리뷰 조회 |
| /item/{item_rid}/review                                 | POST   | 상품 리뷰 작성 |
| /item/{item_rid}/review/{review_id}                     | PUT    | 상품 리뷰 수정 |
| /item/{item_rid}/review/{review_id}                     | DELETE | 상품 리뷰 삭제 |
| /item/{item_rid}/qna                                    | GET    | 상품 문의 조회 |
| /item/{item_rid}/qna                                    | POST   | 상품 문의 작성 |
| /item/{item_rid}/qna/{qna_id}                           | PUT    | 상품 문의 수정 |
| /item/{item_rid}/qna/{qna_id}                           | DELETE | 상품 문의 삭제 |



## 쿠폰

| URL           | Method | 기능      |
| ------------- | ------ | --------- |
| /coupon/issue | POST   | 쿠폰 발급 |







# API Request, Response Data

## 멤버

### 회원가입

```
POST /member/sign-up
```

#### request

| 필드명      | 타입   | 설명       |
| ----------- | ------ | ---------- |
| email       | String | 이메일     |
| password    | String | 비밀번호   |
| nickname    | String | 닉네임     |
| phoneNumber | String | 핸드폰번호 |
| roleId      | int    | 권한ID     |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 로그인

```
POST /member/login
```

#### request

| 필드명   | 타입   | 설명     |
| -------- | ------ | -------- |
| email    | String | 이메일   |
| password | String | 비밀번호 |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 토큰 재발급

```
GET /member/reissue
```

#### request

| 필드명   | 타입   | 설명     |
| -------- | ------ | -------- |
| email    | String | 이메일   |
| password | String | 비밀번호 |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 로그아웃

```
POST /member/logout
```

#### request

| 필드명 | 타입 | 설명 |
| ------ | ---- | ---- |
|        |      |      |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 개인 정보 조회

```
GET /member/info
```

#### request

| 필드명 | 타입   | 설명   |
| ------ | ------ | ------ |
| email  | String | 이메일 |

#### response

| 필드명      | 타입   | 설명       |
| ----------- | ------ | ---------- |
| email       | String | 이메일     |
| nickname    | String | 닉네임     |
| phoneNumber | String | 핸드폰번호 |
| roleId      | int    | 권한ID     |



### 개인 정보 수정

```
PUT /member/info
```

#### request

| 필드명      | 타입   | 설명       |
| ----------- | ------ | ---------- |
| nickname    | String | 닉네임     |
| phoneNumber | String | 핸드폰번호 |
| roleId      | int    | 권한ID     |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |





## 주문

### 비회원 주문

```
POST /order/guest
```

#### request

| 필드명      | 타입   | 설명       |
| ----------- | ------ | ---------- |
| nickname    | String | 닉네임     |
| phoneNumber | String | 핸드폰번호 |
| roleId      | int    | 권한ID     |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 비회원 주문 조회

```
GET /order/guest
```

#### request

| 필드명      | 타입   | 설명       |
| ----------- | ------ | ---------- |
| phoneNumber | String | 핸드폰번호 |

#### response

| 필드명      | 타입                                       | 설명               |
| ----------- | ------------------------------------------ | ------------------ |
| resultCd    | int                                        | 결과 코드          |
| resultMsg   | String                                     | 결과 메시지        |
| orderId     | String                                     | 주문 번호          |
| address     | String                                     | 배송지 정보        |
| orderStatus | Int                                        | 주문 상태          |
| orderItems  | Object List <br />(item id, item quantity) | 주문한 상품 리스트 |



### 회원 주문

```
POST /order/member
```

#### request

| 필드명      | 타입                                       | 설명               |
| ----------- | ------------------------------------------ | ------------------ |
| orderItems  | Object List <br />(item id, item quantity) | 주문한 상품 리스트 |
| address     | String                                     | 배송주소           |
| phoneNumber | String                                     | 휴대폰번호         |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |
| orderId   | String | 주문번호    |



### 회원 주문 조회

```
GET /order/member
```

#### request

| 필드명  | 타입   | 설명     |
| ------- | ------ | -------- |
| orderId | String | 주문번호 |

#### response

| 필드명      | 타입                                       | 설명               |
| ----------- | ------------------------------------------ | ------------------ |
| resultCd    | int                                        | 결과 코드          |
| resultMsg   | String                                     | 결과 메시지        |
| orderId     | String                                     | 주문 번호          |
| address     | String                                     | 배송지 정보        |
| orderStatus | Int                                        | 주문 상태          |
| orderItems  | Object List <br />(item id, item quantity) | 주문한 상품 리스트 |



### 적립

```
POST /order/point
```

#### request

| 필드명  | 타입   | 설명   |
| ------- | ------ | ------ |
| orderId | String | 주문ID |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



## 상품

### 상품 목록 조회

```
GET /item?keyword=키워드&category=카테고리ID&order=정렬기준
```

#### request

| 필드명     | 타입 | 설명       |
| ---------- | ---- | ---------- |
| categoryId | int  | 카테고리ID |

#### response

| 필드명    | 타입           | 설명                       |
| --------- | -------------- | -------------------------- |
| rid       | String         | 리소스 ID(URL 공개되는 id) |
| name      | String         | 상품명                     |
| price     | int            | 가격                       |
| status    | int            | 상태                       |
| createdBy | Object(Member) | 판매자정보                 |



### 상품 상세

```
GET /item/{item_rid}
```

#### request

| 필드명 | 타입   | 설명                       |
| ------ | ------ | -------------------------- |
| rid    | String | 리소스 ID(URL 공개되는 id) |

#### response

| 필드명     | 타입                                                    | 설명                       |
| ---------- | ------------------------------------------------------- | -------------------------- |
| rid        | String                                                  | 리소스 ID(URL 공개되는 id) |
| name       | String                                                  | 상품명                     |
| price      | int                                                     | 가격                       |
| orderCount | int                                                     | 주문수                     |
| status     | int                                                     | 상태                       |
| info       | String                                                  | 상품정보                   |
| imageUrl   | String                                                  | 이미지URL                  |
| categoryId | int                                                     | 카테고리ID                 |
| createdAt  | timestamp                                               | 생성일자                   |
| createdBy  | Object(Member)                                          | 판매자정보                 |
| updatedAt  | timestamp                                               | 수정일자                   |
| itemOption | Object List(itemOptionId, info, status, price, remains) | 상품옵션정보               |



### 상품 리뷰 조회

```
GET /item/{item_rid}/review
```

#### request

| 필드명 | 타입 | 설명 |
| ------ | ---- | ---- |
|        |      |      |

#### response

| 필드명    | 타입      | 설명      |
| --------- | --------- | --------- |
| title     | String    | 제목      |
| content   | String    | 내용      |
| imageUrl  | String    | 이미지URL |
| star      | int       | 별점      |
| createdAt | timestamp | 생성일자  |



### 상품 리뷰 작성

```
POST /item/{item_rid}/review
```

#### request

| 필드명   | 타입   | 설명      |
| -------- | ------ | --------- |
| title    | String | 제목      |
| content  | String | 내용      |
| imageUrl | String | 이미지URL |
| star     | int    | 별점      |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 상품 리뷰 수정

```
PUT /item/{item_rid}/review/{review_id}
```

#### request

| 필드명   | 타입   | 설명      |
| -------- | ------ | --------- |
| title    | String | 제목      |
| content  | String | 내용      |
| imageUrl | String | 이미지URL |
| star     | int    | 별점      |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 상품 리뷰 삭제

```
DELETE /item/{item_rid}/review/{review_id}
```

#### request

| 필드명 | 타입 | 설명 |
| ------ | ---- | ---- |
|        |      |      |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 상품 문의 목록 조회

```
GET /item/{item_rid}/qna
```

#### request

| 필드명 | 타입 | 설명 |
| ------ | ---- | ---- |
|        |      |      |

#### response

| 필드명    | 타입                              | 설명        |
| --------- | --------------------------------- | ----------- |
| resultCd  | int                               | 결과 코드   |
| resultMsg | String                            | 결과 메시지 |
| qnaList   | QnA List(title, createdAt,qna_id) | 문의 목록   |



### 상품 문의 작성

```
POST /item/{item_rid}/qna
```

#### request

| 필드명  | 타입   | 설명 |
| ------- | ------ | ---- |
| title   | String | 제목 |
| content | String | 내용 |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 상품 문의 상세

```
GET /item/{item_rid}/qna/{qna_id}
```

#### request

| 필드명 | 타입 | 설명 |
| ------ | ---- | ---- |
|        |      |      |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |
| title     | String | 제목        |
| content   | String | 내용        |
| createdAt | Date   | 생성일자    |
| updatedAt | Date   | 수정일자    |



### 상품 문의 수정

```
PUT /item/{item_rid}/qna/{qna_id}
```

#### request

| 필드명  | 타입   | 설명 |
| ------- | ------ | ---- |
| title   | String | 제목 |
| content | String | 내용 |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



### 상품 문의 삭제

```
DELETE /item/{item_rid}/qna/{qna_id}
```

#### request

| 필드명 | 타입 | 설명 |
| ------ | ---- | ---- |
|        |      |      |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |



## 쿠폰

### 쿠폰 발급

```
POST /coupon/issue
```

#### request

| 필드명   | 타입 | 설명   |
| -------- | ---- | ------ |
| couponId | int  | 쿠폰ID |

#### response

| 필드명    | 타입   | 설명        |
| --------- | ------ | ----------- |
| resultCd  | int    | 결과 코드   |
| resultMsg | String | 결과 메시지 |

