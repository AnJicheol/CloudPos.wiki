# Payment 모듈 프로세스 문서

## 1. 모듈 개요
- 목적:
  - 주문에 대한 결제 정보를 생성/조회하고, TossPayments 연동을 통해 결제 승인/취소를 처리한다.
  - 결제 수단(PaymentMethod)을 관리한다.
- 담당 범위:
  - Payment 엔티티 생성, 조회, 상태 변경 (BEFORE_PAYMENT/COMPLETED/FAILED/CANCELED)
  - 결제 수단 등록/활성/비활성/삭제/조회
  - TossPayments 결제 승인/취소 호출 및 결과 저장
  - 결제 결과(성공/실패/취소)를 주문 모듈에 콜백 (PaymentOutApi)
- 비고(다른 모듈과의 경계):
  - Order 모듈
    - `OrderApi.getOrder(orderId)`로 주문 정보 조회
    - `PaymentOutApi` 구현(`OrderApiImpl`)을 통해 `PaymentResultListener`에 결제 결과 통보
  - PG 모듈(TossPayments)
    - `TossPaymentService`에서 RestTemplate로 직접 호출

<br>

## 2. 프로세스 흐름
<img width="1788" height="532" alt="image" src="https://github.com/user-attachments/assets/601dd27b-33d5-4153-89e6-1cd162fd7083" />

1) 결제 생성(내부 Payment 생성)
- `POST /payments`
- PaymentController
  - `OrderApi.getOrder(orderId)`로 주문 조회
  - `PaymentService.createPayment(order, request)` 호출
- PaymentService
  - `PaymentRepository.findByOrderId(orderId)`로 중복 결제 여부 체크
  - 주문 금액(`order.totalAmount > 0`) 검증
  - `PaymentMethodRepository.findById(paymentMethodId)`로 결제 수단 조회
  - ULID 기반 `paymentId` 생성
  - Payment(상태: BEFORE_PAYMENT) 저장

2) 결제 조회
- `GET /payments/{orderId}`
- PaymentService에서 `PaymentRepository.findByOrderId(orderId)`로 조회
- Payment → PaymentResponse 변환 후 반환

3) 결제 수단 관리
- `PaymentMethodController`를 통해
  - 등록: `POST /payments/methods`
  - 활성/비활성: `PATCH /payments/methods/{id}/activate | /deactivate`
  - 삭제: `DELETE /payments/methods/{id}`
  - 조회: `GET /payments/methods`, `GET /payments/methods/active`

4) Toss 결제 승인
- 프론트에서 결제 완료 후 `paymentKey, orderId, amount` 확보
- `POST /payments/toss/confirm`
- TossPaymentService.confirmPayment()
  - Basic Auth 헤더 생성 (secretKey 기반)
  - `{toss.base-url}/confirm` 호출
  - Toss 응답(TossPaymentResponse) 수신
  - `PaymentRepository.findByOrderId(orderId)`로 Payment 조회
  - TossPayment 저장, Payment 상태를 COMPLETED로 변경
  - `paymentOutApi.onPaymentSuccess(orderId)`로 주문 모듈에 성공 통보

5) Toss 결제 취소
- `POST /payments/toss/cancel/{paymentKey}?orderId=&cancelReason=`
- TossPaymentService.cancelPayment()
  - `{toss.base-url}/{paymentKey}/cancel` 호출
  - TossPayment 상태를 CANCELED, isCancelable=false로 변경
  - 연관 Payment 상태를 CANCELED로 변경
  - `paymentOutApi.onPaymentCanceled(orderId)`로 주문 모듈에 취소 통보

<br>

## 3. 입출력 (Controller/API)

### 3.1 공통
- 공통 요청 헤더:
  - `Authorization: Bearer {accessToken}` (프로젝트 공통 정책)
  - `Content-Type: application/json`
- 공통 응답 포맷:
  - 성공: 각 API별 DTO(JSON) 그대로 응답
  - 실패: GlobalExceptionHandler에서 정의한 공통 에러 포맷 사용(가정)

---

### 3.2 PaymentController (`/payments`)

- 엔드포인트:  
  - `POST /payments`
    - 요청 바디: `PaymentRequest`
      ```json
      {
        "orderId": "주문 ULID 또는 비즈니스 키",
        "paymentMethodId": 1
      }
      ```
    - 응답 바디: `PaymentResponse`
      ```json
      {
        "id": 1,
        "orderId": "01JFX7J0B4H26KCPW5...",
        "amountFinal": 30000,
        "methodName": "카드결제",
        "status": "BEFORE_PAYMENT",
        "createdAt": "2025-11-03T12:34:56",
        "updatedAt": "2025-11-03T12:34:56"
      }
      ```
    - 상태코드:
      - 200 OK: 결제 생성 성공
      - 400 Bad Request: 금액 0원 이하, 잘못된 paymentMethodId 등
      - 404 Not Found: 주문 정보 없음
      - 409 Conflict: 이미 결제가 생성된 주문

  - `GET /payments/{orderId}`
    - 요청 바디: 없음
    - 응답 바디: `PaymentResponse`
    - 상태코드:
      - 200 OK: 조회 성공
      - 404 Not Found: 결제 정보 없음

---

### 3.3 PaymentMethodController (`/payments/methods`)

- 엔드포인트:
  - `POST /payments/methods`
    - 요청 바디: `PaymentMethodRequest`
      ```json
      {
        "code": "CARD",
        "name": "카드결제"
      }
      ```
    - 응답 바디: `PaymentMethodResponse`
    - 상태코드:
      - 200 OK
      - 400 Bad Request: 중복 코드 등

  - `PATCH /payments/methods/{id}/activate`
    - 요청/응답 바디: 없음
    - 상태코드:
      - 204 No Content
      - 404 Not Found

  - `PATCH /payments/methods/{id}/deactivate`
    - 요청/응답 바디: 없음
    - 상태코드:
      - 204 No Content
      - 404 Not Found

  - `DELETE /payments/methods/{id}`
    - 요청/응답 바디: 없음
    - 상태코드:
      - 204 No Content
      - 404 Not Found

  - `GET /payments/methods`
    - 요청 바디: 없음
    - 응답 바디: `PaymentMethodResponse[]`
    - 상태코드:
      - 200 OK

  - `GET /payments/methods/active`
    - 요청 바디: 없음
    - 응답 바디: `PaymentMethodResponse[]`
    - 상태코드:
      - 200 OK

---

### 3.4 TossPaymentController (`/payments/toss`)

- 엔드포인트:
  - `POST /payments/toss/confirm`
    - 요청 바디: `TossPaymentRequest`
      ```json
      {
        "paymentKey": "pay_2025110312345678abcd",
        "orderId": "01JFX7J0B4H26KCPW5...",
        "amount": 30000
      }
      ```
    - 응답 바디: `TossPaymentResponse` (Toss 응답 매핑)
    - 상태코드:
      - 200 OK: 결제 승인 성공
      - 400/404: 주문/결제 정보 없음, 잘못된 요청
      - 5xx: Toss API 또는 내부 서버 오류

  - `POST /payments/toss/cancel/{paymentKey}`
    - 요청 파라미터:
      - `paymentKey` (Path)
      - `orderId` (Query, 필수)
      - `cancelReason` (Query, 선택, default: "사용자 요청에 의한 취소")
    - 응답 바디: `TossPaymentResponse`
    - 상태코드:
      - 200 OK: 결제 취소 성공
      - 400/404: 잘못된 paymentKey, 결제 정보 없음
      - 5xx: Toss API 또는 내부 서버 오류

<br>

## 4. 외부 연동 (DB / Redis / 기타)

### 4.1 DB

- 사용하는 테이블:
  - `payment` (Payment)
  - `payment_method` (PaymentMethod)
  - `toss_payment` (TossPayment)

- 주요 컬럼/인덱스:

  1) `payment`
  - 주요 컬럼:
    - `id` (PK)
    - `payment_id` (UNIQUE)
    - `order_id` (UNIQUE)
    - `payment_method_id` (FK)
    - `payment_status` (BEFORE_PAYMENT/COMPLETED/FAILED/CANCELED)
    - `amount_final`
    - `created_at`, `updated_at`
  - 인덱스:
    - PK: `id`
    - UNIQUE: `payment_id`, `order_id`
    - FK 인덱스: `payment_method_id`

  2) `payment_method`
  - 주요 컬럼:
    - `id` (PK)
    - `code` (UNIQUE)
    - `name`
    - `is_active`
    - `created_at`, `updated_at`
  - 인덱스:
    - PK: `id`
    - UNIQUE: `code`

  3) `toss_payment`
  - 주요 컬럼:
    - `payment_key` (PK)
    - `payment_id` (FK → payment.id)
    - `total_amount`
    - `method`
    - `status`
    - `requested_at`, `approved_at`
    - `failure_reason`
    - `is_cancelable`
    - `created_at`
  - 인덱스:
    - PK: `payment_key`
    - FK 인덱스: `payment_id`

- 트랜잭션 규칙:
  - `PaymentService` 및 `PaymentMethodService` 메서드는 기본적으로 `@Transactional`
  - Toss 승인/취소(`TossPaymentService`)도 승인/취소 처리 + DB 반영을 하나의 트랜잭션으로 처리
  - 예외 발생 시 해당 트랜잭션 내 DB 변경은 롤백

---

### 4.2 Redis
- 키 패턴: 사용 안 함 (현재 코드 기준)
- TTL: N/A
- 사용 목적(캐시/세션/상태): N/A  
  > 필요 시 향후 결제 상태 캐시, 락 등에 활용 가능

---

### 4.3 기타 외부 API / 서비스

- TossPayments API
  - 호출 대상:
    - 승인: `POST {toss.base-url}/confirm`
    - 취소: `POST {toss.base-url}/{paymentKey}/cancel`
  - 인증:
    - HTTP Basic Auth (`Authorization: Basic base64(secretKey + ":")`)
  - 타임아웃/재시도 정책:
    - RestTemplate 기본 설정 사용 (명시적 타임아웃/재시도 없음)
    - 오류 발생 시 예외 발생 → 상위에서 처리

- Order 모듈
  - `OrderApi.getOrder(orderId)` : 주문 조회
  - `PaymentOutApi` (OrderApiImpl에서 구현)
    - `onPaymentSuccess(orderId)`
    - `onPaymentFailure(orderId)`
    - `onPaymentCanceled(orderId)`

<br>

## 5. 에러 / 예외 정책

- 비즈니스 예외 (설계용 코드 예시):
  - 코드: P001 / 설명: 이미 해당 주문에 결제가 존재 / HTTP: 409
  - 코드: P002 / 설명: 결제 금액이 0원 이하인 주문 / HTTP: 400
  - 코드: P003 / 설명: 유효하지 않은 결제 수단 ID / HTTP: 404
  - 코드: P004 / 설명: 주문에 대한 Payment 없음 / HTTP: 404
  - 코드: P005 / 설명: paymentKey에 해당하는 TossPayment 없음 / HTTP: 404
  - 코드: P006 / 설명: 중복 결제수단 코드 등록 시도 / HTTP: 400

- 시스템 예외 처리:
  - Toss API 호출 시:
    - `HttpClientErrorException` → Toss 응답 메시지를 로그로 남기고 `RuntimeException` 래핑
    - 기타 `Exception` → "서버 내부 오류 발생" 형태로 래핑
  - 전역 핸들러 여부:
    - 모듈 수준 핸들러는 없음
    - 프로젝트 GlobalExceptionHandler에서 HTTP 코드/응답 포맷 최종 결정

- 재시도/보상 처리:
  - Toss 승인/취소 실패 시:
    - 승인 실패: `paymentOutApi.onPaymentFailure(orderId)` 호출 후 예외 던짐
    - 취소 실패: 주문 모듈 콜백 없이 예외 던짐 (운영자가 후처리)
  - 자동 재시도 로직 없음 (필요 시 상위 서비스/배치에서 재시도 설계)

<br>

## 6. 변경 이력
| 날짜       | 변경 내용                                      | 작성자 |
|-----------|-----------------------------------------------|--------|
| 2025-11-17 | Payment 모듈 위키 기본 프로세스 문서 초안 작성 | 신수호   |
