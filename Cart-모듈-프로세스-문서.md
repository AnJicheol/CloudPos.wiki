
## 1. 모듈 개요

- 목적: 
	사용자의 장바구니 생성, 상품 추가, 수량 수정,삭제, 결제단계 진입 까지의 상태 관리 
	redis 를 사용하여 장바구니 데이터를 관리하고 TTL 을 이용해 장바구니를 자동 만료 지능을 지원한다.
- 담당 범위
	- 장바구니 생성
	- 장바구니 상품추가, 수량 수정
	- 결제 상태(진입, 성공, 취소)에 따른 장바구니 상태 변경
	- 상태관리
	- 만료시 장바구니 삭제
- 비고(다른 모듈과의 경계):
	- Product 모듈: 상품 요약 정보 조회
	- Order 모듈: 결제 상태 받기, 장바구니 상품 리스트 전송

  

## 2. 프로세스 흐름

동작 순서 등등 draw.io 이용해 첨부  
1. 사용자가 상품 페이지에 들어오면 **장바구니 생성**
	CartService가 redis 에 장바구니 키 생성, TTL 부여
2. 상품 담기를 누르면
	- 상품이 없다면 **장바구니에 상품ID 추가(수량 1 )**
	- 상품이 있다면 **장바구니 안 상품ID 수량 +1**
3. 장바구니 안 상품 수량 수정(+1, -1) 시 수량 수정 
4. 결제 진입 시 상태 변경, 장바구니 목록 전송, 장바구니 수정 불가 
	- 결제 성공 시 장바구니 삭제
	- 실패 시 상태 (진행중) 으로 다시 변경 

## 3. 입출력 (Controller/API)

- 엔드포인트:
	- `POST /api/carts` → 장바구니 생성
    - `GET /api/carts/{cartId}` → 장바구니 전체 조회
    - `POST /api/carts/{cartId}/items` → 상품 추가
    - `PUT /api/carts/{cartId}/items/{productId}` → 수량 변경
    - `DELETE /api/carts/{cartId}/items/{productId}` → 상품 삭제
    - `POST /api/carts/{cartId}/checkout` → 결제 시작
    - `POST /api/carts/{cartId}/checkout/success` → 결제 성공
    - `POST /api/carts/{cartId}/checkout/cancel` → 결제 취소

### 1) 장바구니 생성

- **METHOD /path** : `POST /api/carts`
- **요청 바디**: 없음
- **응답 바디**:
    `{   "cartId": "01JDX0W1G92C0Q3K3X9Y3S7N9P",   "state": "EMPTY" }`
    
- **상태코드**: `200 OK`  
   

### 2) 첫 상품 담기

- **METHOD /path**: `POST /api/carts/{cartId}/items:first`    
- **요청 바디**:  `{ "productId": "01JEVZV2Y7KQX6A6C3T4J2D9R5" }`
    
- **응답 바디**
```
{   
	"quantity": 1,   
	"state": "IN_PROGRESS" 
}
```    
- **상태코드**: `200 OK`
    
### 3) 수량 +1
- **METHOD /path**: `POST /api/carts/{cartId}/items/{productId}/inc`
- **요청 바디**: 없음
- **응답 바디**  
```
{   
	"quantity": 2,   
	"state": "IN_PROGRESS" 
}
   ```
    
- **상태코드**: `200 OK`

### 4) 수량 -1

- **METHOD /path**: `POST /api/carts/{cartId}/items/{productId}/dec`
- **요청 바디**: 없음
- **응답 바디**
```
{   
	"quantity": 1,   
	"state": "IN_PROGRESS" 
}
```    
- **상태코드**  
    `200 OK` (감소 성공 시)  
    `400 Bad Request` (이미 최소 수량이라 감소 불가 시 `IllegalStateException` 발생)

### 5) 상품 제거
- **METHOD /path**: `DELETE /api/carts/{cartId}/items/{productId}`
- **요청 바디**: 없음
- **응답 바디**
```
{ 
	"state": "IN_PROGRESS" 
}
```    
- **상태코드**  
    `200 OK`
    
- **오류 가능성(참고)**  
    `410 Gone`, `409 Conflict`
    

### 6) 장바구니 전체 조회

- **METHOD /path**  
    `GET /api/carts/{cartId}`
    
- **요청 바디**:없음
    
- **응답 바디**
    
```
 [    
	 "product": 
	{       
		"productId": "P-10001",       
		"name": "아메리카노",       
		"price": 4500,       
		"imageUrl": "https://.../americano.png"     
		},     
		"quantity": 2   
	},   
	{     
	"product": 
	{       
		"productId": "P-20002",       
		"name": "카페라떼",       
		"price": 5000,       
		"imageUrl": "https://.../latte.png"     
		},     
		"quantity": 1   
	} 
]
```
    
- **상태코드**: `200 OK`

### 7) 장바구니 비우기(키 삭제)

- **METHOD /path**: `DELETE /api/carts/{cartId}`
- **요청 바디**: 없음
- **응답 바디**: 없음
- **상태코드**: `204 No Content`
  

## 4. 외부 연동 (DB / Redis / 기타)

- DB
    - 사용하는 테이블:
- Redis
    - 키 패턴:  
		itemsKey(String cartId) { return "cart:" + cartId + ":items"; }  
		- cart:{cartId}:items - 상품 ID 리스트
		- cart:{cartId}:state - 장바구니 상태
		- cart:{cartId}:qty:{productId} - 각 상품의 수량
		itemSetKey(String cartId) { return "cart:" + cartId + ":itemset"; }  
		qtyKey(String cartId, String productId) { return "cart:" + cartId + ":qty:" + productId; } 
		stateKey(String cartId) { return "cart:" + cartId + ":state"; }
    - TTL:
    - 사용 목적(캐시/세션/상태):
- 기타 외부 API
    - 호출 대상:
    - 타임아웃/재시도 정책:

  

## 5. 에러 / 예외 정책


- 비즈니스 예외:

| 예외 클래스                    | 설명               |
| ------------------------- | ---------------- |
| InvalidCartStateException | 장바구니 상태가 올바르지 않음 |
| CartExpiredException      | 장바구니가 만료됨        |

- 시스템 예외 처리:

| 예외 클래스                | 설명               |
| --------------------- | ---------------- |
| IllegalStateException | 장바구니 상태가 올바르지 않음 |

- 재시도/보상 처리: 없음

  

## 6. 변경 이력

| 날짜         | 변경 내용                 | 작성자 |
| ---------- | --------------------- | --- |
| 2025-11-12 | Cart 모듈 프로세스 문서 최초 수정 | 김유정 |