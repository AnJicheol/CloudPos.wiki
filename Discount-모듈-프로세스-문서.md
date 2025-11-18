# 1. 모듈 개요
* 목적:

  * 할인(Discount) 정보를 생성, 조회, 검증하기 위한 API 제공

  * 할인 기간 검증을 통해 유효한 할인 코드만 사용할 수 있도록 보장
* 담당 범위:
  * 할인 생성
  * 할인 목록 조회
  * 할인 선택
  * 유효 기간 검증(시작일/종료일)
* 비고(다른 모듈과의 경계):
  * Payment 모듈: 할인 정보 전송
# 2. 프로세스 흐름
<img width="681" height="255" alt="image" src="https://github.com/user-attachments/assets/ba57909b-9e50-4dc5-b3e1-706bfec06f5d" />


# 3. 입출력 (Controller/API)
* 엔드포인트:
  * `GET /api/discounts/` -> 할인 목록 조회
  * `GET /api/discounts/{discountName}` -> 할인 선택
  * `POST /api/discounts/create` -> 할인 생성

## 공통
  * 공통 요청 헤더:
    `Content-Type: application/json`
  * 공통 응답 포맷: 없음

***

## 1) 할인 목록 조회
  * METHOD /path : `GET /api/discounts/`
  * 요청 바디: 없음
  * 응답 바디:
  ```json
[
  {
    "discountId": "D-10000",
    "name": "SaturdayDiscount",
    "amount": 10000,
    "discountStart": "2025-11-22T00:00:00",
    "discountEnd": "2025-11-22T23:59:59.999"
  },
  {
    "discountId": "D-20000",
    "name": "SundayDiscount",
    "amount": 10000,
    "discountStart": "2025-11-23T00:00:00",
    "discountEnd": "2025-11-23T23:59:59.999"
  },
  {
    "discountId": "D-00000",
    "name": "WelcomeDiscount",
    "amount": 10000,
    "discountStart": "2025-11-01T00:00:00",
    "discountEnd": "2025-11-30T23:59:59.999"
  }
]
  ```
  * 상태코드: `200 OK`
## 2) 할인 선택
  * METHOD /path : `GET /api/discounts/{discountName}`
  * 요청 바디: 없음
  * 응답 바디:
  ```json
  {
  "discountId": "D-00000",
  "name": "WelcomeDiscount",
  "amount": 10000,
  "discountStart": "2025-11-01T00:00:00",
  "discountEnd": "2025-11-30T23:59:59.999"
  }
  ```
  * 상태코드: `200 OK`(선택 성공 시)
             `500`(아직 사용 가능일이 아니거나 지났을 경우)
## 3) 할인 생성
  * METHOD /path : 'POST /api/discounts//create'
  * 요청 바디:
  ```json
  {
  "discountId": "D-00000",
  "name": "WelcomeDiscount",
  "amount": 10000,
  "discountStart": "2025-11-01T00:00:00.000Z",
  "discountEnd": "2025-11-30T23:59:59.999Z"
  }
  ```
  * 응답 바디: 없음
  * 상태코드: `201 Created`
# 4. 외부 연동(DB / Redis / 기타)
* DB
  * 사용하는 테이블:
    * `discounts`
  * 주요 컬럼/인덱스:
    * `discounts.discount_id(UNIQUE)`
  * 트랜잭션 규칙:
    * 생성: `@Transactional`
    * 조회: `@Transactional(readOnly = true)`
# 5. 에러 / 예외 정책(
* 시스템 예외 처리:

| 예외 클래스              | 설명                         |
|-------------------------|------------------------------|
| IllegalArgumentException | 할인 기간이 되지 않았거나, 지남 |
* 재시도/보상 처리: 없음
# 6. 변경 이력
|날짜|변경내용|작성자|
|----|-------|---|
|2025-11-18|Discount 모듈 프로세스 문서 최초 작성|안희건|