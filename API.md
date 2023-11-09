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

| URL           | Method | 기능              |
| ------------- | ------ | ----------------- |
| /coupon/issue | POST   | 쿠폰 발급         |
| /coupon/apply | POST   | 결제 시 쿠폰 적용 |

