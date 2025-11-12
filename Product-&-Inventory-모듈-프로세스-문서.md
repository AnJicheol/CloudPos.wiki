## 1. 모듈 개요

- **목적:**  
    상품(Product) 정보를 기준으로 매장(Inventory)별 상품 등록·조회·삭제를 처리하는 관리 모듈입니다.  
    POS 시스템 내 상품 기준 데이터 및 매장별 판매 상품 정보를 일관되게 유지하기 위한 핵심 도메인입니다.
    
- **담당 범위:**
    
    - Product: 상품 생성, 조회, 검색, 수정, 아카이브(논리삭제)
        
    - Inventory: 매장 생성, 매장별 상품 등록/조회/삭제
        
- **비고(다른 모듈과의 경계):**
    
    - Cart/Order 모듈은 상품 조회만 참조합니다.
        
    - 상품 상태(ARCHIVED)는 판매 불가 상태를 의미하며, 본사 상품 엔티티는 물리 삭제되지 않습니다.
        
        <br>

---

## 2. 프로세스 흐름

<img width="953" height="213" alt="image" src="https://github.com/user-attachments/assets/8699cd2c-4868-421f-a2e7-d8d405b6ec4d" />


---

## 3. 입출력 (Controller/API)

### **공통**

- **공통 요청 헤더:**  
    `Content-Type: application/json`  
    
- **공통 응답 포맷:**
    
    `{   "timestamp": "2025-11-12T00:00:00Z",   "status": 200,   "data": {...},   "error": null }`
    

---

### **Inventory 관련**

#### 3.1 신규 매장 생성

- 엔드포인트: `POST /api/inventories`
    
- 요청 바디:
    
    `{ "name": "잠실점" }`
    
- 응답 바디:
    
    `"01JEXM3N8W3K2H0S9K3E7P2X8F"`
    
- 상태코드: `201 Created`
    

#### 3.2 매장에 상품 추가

- 엔드포인트: `POST /api/inventories/{inventoryId}/products`
    
- 요청 바디:
    
    `{ "productId": "01JEVZV2Y7KQX6A6C3T4J2D9R5" }`
    
- 응답 바디: 없음
    
- 상태코드: `204 No Content`
    

#### 3.3 매장 내 상품 목록 조회

- 엔드포인트: `GET /api/inventories/{inventoryId}/products`
    
- 응답 바디:
        
    ```
    {   
	    "productId": "01JEVZV2Y7KQX6A6C3T4J2D9R5",   
	    "name": "아메리카노",   
	    "price": 3000,   
	    "status": "ACTIVE",   
	    "imageUrl": "https://.../americano.png" 
    }
    ```
    
- 상태코드: `200 OK`
    

#### 3.4 매장에서 상품 제거

- 엔드포인트: `DELETE /api/inventories/{inventoryId}/products/{productId}`
    
- 요청 바디: 없음
    
- 응답 바디: 없음
    
- 상태코드: `204 No Content`
    

---

### **Product 관련**

#### 3.5 신규 상품 등록

- 엔드포인트: `POST /api/products`
    
- 요청 바디:
    
    `{   "name": "아메리카노",   "price": 3000,   "imageUrl": "https://.../americano.png" }`
    
- 응답 바디:
    
    ```
    {   
	    "id": 1,   
	    "productId": "01JEVZV2Y7KQX6A6C3T4J2D9R5",   
	    "name": "아메리카노",   
	    "price": 3000,   
	    "status": "ACTIVE",   
	    "imageUrl": "https://.../americano.png" 
    }
    ```
    
- 상태코드: `201 Created`
    

#### 3.6 상품 단건 조회

- 엔드포인트: `GET /api/products/{productId}`
    
- 요청 바디: 없음
    
- 응답 바디: 

    ```
    {   
	    "id": 1,   
	    "productId": "01JEVZV2Y7KQX6A6C3T4J2D9R5",   
	    "name": "아메리카노",   
	    "price": 3000,   
	    "status": "ACTIVE",   
	    "imageUrl": "https://.../americano.png" 
    }
    ```
- 상태코드: `200 OK` / `404 Not Found`
    

#### 3.7 상품 목록 및 검색

- 엔드포인트: `GET /api/products?name={keyword}&page={n}&size={m}`
    
- 요청 바디: 없음
    
- 응답 바디: 

```
    {   
	    "content": [
		    {
		      "id": 1,
		      "productId": "01JEVZV2Y7KQX6A6C3T4J2D9R5",
		      "name": "아메리카노",
		      "price": 3000,
		      "status": "ACTIVE",
		      "imageUrl": "https://example.com/images/americano.png"
		    },
		    {
		      "id": 2,
		      "productId": "01JEVZV2Y7KQX6A6C3T4J2D9R6",
		      "name": "카페라떼",
		      "price": 3500,
		      "status": "ACTIVE",
		      "imageUrl": "https://example.com/images/cafelatte.png"
		    }
	    ],
	  "pageable": {
		    "pageNumber": 0,
		    "pageSize": 10,
		    "sort": {
		      "empty": true,
		      "sorted": false,
		      "unsorted": true
	    },
		    "offset": 0,
		    "paged": true,
		    "unpaged": false
	  },
	  "totalElements": 2,
	  "totalPages": 1,
	  "last": true,
	  "size": 10,
	  "number": 0,
	  "sort": {
	    "empty": true,
	    "sorted": false,
	    "unsorted": true
	  },
	  "numberOfElements": 2,
	  "first": true,
	  "empty": false
	    }
    ```


- 상태코드: `200 OK`
    

#### 3.8 상품 정보 수정

- 엔드포인트: `PATCH /api/products/{productId}`
    
- 요청 바디:
    
    `{ "name": "아이스 아메리카노", "price": 3200 }`
    
- 응답 바디: 없음
    
- 상태코드: `204 No Content`
    

#### 3.9 상품 아카이브(논리 삭제)

- 엔드포인트: `DELETE /api/products/{productId}`
    
- 요청 바디: 없음
    
- 응답 바디: 없음
    
- 상태코드: `204 No Content`
    
    <br>

---

## 4. 외부 연동 (DB / Redis / 기타)

- **DB**
    
    - 사용하는 테이블:
        
        - `products`
            
        - `inventories`
            
            
    - 주요 컬럼/인덱스:
        
        - `products.product_id (UNIQUE)`
            
            
    - 트랜잭션 규칙:
        
        - 생성/수정/삭제: `@Transactional`
            
        - 조회: `@Transactional(readOnly = true)`
            
        - 매장 상품 추가 시 중복 등록 방지 (UNIQUE 제약)
            
        <br>

---

## 5. 에러 / 예외 정책

### 5.1 비즈니스 예외

|예외 클래스|설명|발생 조건|HTTP 상태|응답 예시|
|---|---|---|---|---|
|`ProductNotFoundException`|상품이 존재하지 않음|잘못된 `productId`로 조회/수정/삭제 요청 시|`404 Not Found`|`json\n{ "message": "Product not found: 01J...", "domain": "product" }\n`|
|`InventoryNotFoundException`|매장이 존재하지 않음|존재하지 않는 `inventoryId`로 요청 시|`404 Not Found`|`text\n해당 매장이 존재하지 않습니다. inventoryId=01J...\n`|
|`DuplicateStoreProductException`|동일 상품 중복 등록|동일 `(inventoryId, productId)` 조합으로 등록 요청 시|`409 Conflict`|`text\n이미 등록된 상품입니다. inventoryId=01J..., productId=01J...\n`|


---

### 5.2 시스템 예외 처리

|예외 클래스|설명|HTTP 상태|응답 예시|
|---|---|---|---|
|`IllegalArgumentException`|잘못된 요청 인자, 검증 실패|`400 Bad Request`|`json\n{\n "timestamp": "2025-11-12T09:00:00Z",\n "status": 400,\n "error": "Bad Request",\n "message": "유효하지 않은 파라미터입니다.",\n "path": "/api/inventories/..."\n}\n`|

- 처리 위치: `GlobalExceptionHandler`
    
- `@Valid` 검증 실패 시 별도 핸들러 미구현 → Spring 기본 처리로 400 반환
    

---

### 5.3 재시도 / 보상 처리

- 없음
    
- 트랜잭션 실패 시 롤백으로 데이터 일관성 보장
    
- 중복 등록 등은 비즈니스 검증 + DB 유니크 제약으로 차단

---

## 6. 변경 이력

| 날짜         | 변경 내용                        | 작성자  |
| ---------- | ---------------------------- | ---- |
| 2025-11-12 | Product & Inventory 모듈 최초 작성 | 김에스더 |

---
