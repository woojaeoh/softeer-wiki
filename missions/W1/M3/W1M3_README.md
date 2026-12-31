## 2. 데이터 관계와 그레인 파악

### 2-1. 테이블별 그레인 및 식별자

Grain(그레인)이란 테이블의 한 행이 의미하는 데이터의 기본 단위이다.

| 테이블 | 행 수 | PK | FK | 그레인 |
|---|---:|---|---|---|
| customer | 599 | customer_id | store_id, address_id | 고객 한 명 |
| rental | 16,044 | rental_id | inventory_id, customer_id, staff_id | 영화 사본의 대여 이력 한 건 |
| payment | 16,044 | payment_id | customer_id, staff_id, rental_id | 고객의 결제 이력 한 건 |
| inventory | 4,581 | inventory_id | film_id, store_id | 특정 지점에 보유된 개별 영화 사본 한 개 |
| film | 1,000 | film_id | language_id, original_language_id | 영화 작품 한 편 |
| film_category | 1,000 | film_id + category_id | film_id, category_id | 영화와 카테고리의 연결 한 건 |
| category | 16 | category_id | - | 영화 카테고리 한 개 |
| store | 2 | store_id | manager_staff_id, address_id | 영화 대여 지점 한 개 |

※ customer, film, category의 행 수는 기본 Sakila 데이터 건수를 기준으로 작성하였다.

### 2-2. 테이블 간 관계 및 JOIN 이후 그레인

INNER JOIN과 스키마상 허용되는 관계를 기준으로 정리하였다.

| 부모 엔티티 | 자식 엔티티 | 관계 | 식별 여부 | JOIN 결과의 그레인 |
|---|---|---|---|---|
| customer | rental | 1:N | 비식별 | 대여 이력 한 건 |
| rental | payment | 1:N | 비식별 | 대여와 연결된 결제 한 건 |
| inventory | rental | 1:N | 비식별 | 대여 이력 한 건 |
| film | inventory | 1:N | 비식별 | 영화 사본 한 개 |
| film | film_category | 1:N | 식별 | 영화와 카테고리의 연결 한 건 |
| category | film_category | 1:N | 식별 | 영화와 카테고리의 연결 한 건 |
| store | customer | 1:N | 비식별 | 고객 한 명 |
| store | inventory | 1:N | 비식별 | 영화 사본 한 개 |
| customer | payment | 1:N | 비식별 | 결제 이력 한 건 |

#### film_category의 식별 관계

film_category는 film과 category 사이의 M:N 관계를 해소하기 위한 교차 엔티티이다.

film_id와 category_id를 복합 PK로 사용하며, 두 컬럼 모두 부모 엔티티의 PK를 참조하는 FK이다. 따라서 두 부모 엔티티와 식별 관계를 가진다.

M:N 관계를 교차 엔티티로 해소한다고 해서 반드시 식별 관계가 되는 것은 아니다. 교차 엔티티의 PK 구성 방식에 따라 식별 관계 또는 비식별 관계가 결정된다.

#### film과 inventory의 차이

- film: 영화 작품 자체에 대한 정보를 관리한다.
- inventory: 각 지점에서 보유하고 있는 개별 영화 사본을 관리한다.
- rental: 영화 작품 자체가 아닌 개별 영화 사본을 대여하므로 inventory_id를 FK로 사용한다.

### 2-3. NULL 허용 컬럼 및 실제 NULL 데이터 분석

information_schema.COLUMNS를 통해 연결 컬럼과 날짜 컬럼 중 NULL을 허용하는 컬럼을 확인하였다.

이후 COUNT(*)와 COUNT(컬럼명)의 차이를 이용하여 실제 NULL 데이터의 건수를 검증하였다.

| 테이블 | 컬럼 | NULL 허용 여부 | 전체 행 수 | NULL 건수 | NULL의 업무적 의미 |
|---|---|---|---:|---:|---|
| customer | last_update | YES | 599 | 0 | 고객 정보의 생성 또는 최근 수정 시점이 기록되지 않음 |
| film | original_language_id | YES | 1,000 | 1,000 | 영화의 원래 언어가 별도로 기록되지 않음 |
| film | release_year | YES | 1,000 | 0 | 영화의 개봉 연도가 기록되지 않음 |
| payment | last_update | YES | 16,044 | 0 | 결제 정보의 생성 또는 최근 수정 시점이 기록되지 않음 |
| payment | rental_id | YES | 16,044 | 0 | 특정 대여 이력에 직접 연결되지 않은 결제 |
| rental | return_date | YES | 16,044 | 183 | 반납 일시가 기록되지 않은 대여 이력 |

#### 분석 결과

- rental.return_date: 전체 대여 이력 16,044건 중 183건(약 1.14%)의 반납 일시가 기록되지 않았다. 이는 데이터 오류가 아니라 미반납이라는 업무 상태를 표현할 수 있다.
- film.original_language_id: 전체 1,000건이 NULL이었다. 일반 언어 정보를 저장하는 language_id와는 별도의 컬럼이므로 영화의 언어 정보 자체가 누락되었다고 판단해서는 안 된다.
- payment.rental_id: 스키마상 특정 대여 이력과 연결되지 않은 결제도 허용하지만, 현재 데이터에서는 모든 결제가 대여 이력과 연결되어 있다.
- 나머지 컬럼에서는 NULL을 허용하지만 실제 NULL 데이터는 존재하지 않았다.

#### NULL 허용 여부와 실제 NULL 데이터의 차이

- NULL 허용 여부: 스키마에서 NULL 값의 저장을 허용하는지에 대한 구조적 정의이다.
- 실제 NULL 데이터: 현재 저장된 레코드 중 NULL 값이 존재하는지를 의미한다.

NULL을 단순한 결측치로 판단하거나 제거하기 전에 해당 값이 업무적으로 무엇을 의미하는지 파악해야 한다.

### 2-4. rental과 payment의 관계 추가 검증

rental과 payment의 전체 행 수가 동일하다는 것을 확인하였다.

두 테이블이 실제 데이터에서 1:1 형태로 연결되어 있는지 확인하기 위해 COUNT, COUNT(DISTINCT), GROUP BY, HAVING을 활용하여 추가 검증을 수행하였다.

| 검증 항목 | 결과 |
|---|---:|
| 전체 대여 건수 | 16,044 |
| 전체 결제 건수 | 16,044 |
| payment.rental_id의 NULL 건수 | 0 |
| payment.rental_id의 고유 개수 | 16,044 |
| 동일 rental_id를 참조하는 중복 결제 | 0 |

#### 검증 결과

현재 샘플 데이터에서는 하나의 대여 이력이 하나의 결제 이력과 연결되는 1:1 형태를 보인다.

하지만 payment.rental_id에 UNIQUE 제약조건이 존재하지 않으므로, 스키마상 하나의 대여에 여러 결제가 발생할 수 있는 1:N 관계이다.

따라서 두 테이블의 행 수가 같다는 사실만으로 관계를 판단해서는 안 되며, PK, FK, UNIQUE 등의 제약조건과 실제 데이터의 중복 여부를 함께 확인해야 한다.

### 2-5. 비즈니스 지표 작성 시 주의사항

| 분석 목적 | 기준 테이블 | 집계 단위 | 주의사항 |
|---|---|---|---|
| 전체 고객 수 | customer | 고객 | rental과 JOIN하면 고객 정보가 반복될 수 있음 |
| 전체 대여 건수 | rental | 대여 | payment와 JOIN하면 대여 건수가 중복 집계될 가능성이 있음 |
| 전체 매출 | payment | 결제 | JOIN 과정에서 결제 정보의 중복 및 누락 여부 확인 |
| 영화별 대여 횟수 | rental | 대여 | inventory를 거쳐 film과 연결 |
| 영화 작품 수 | film | 영화 작품 | inventory의 행 수와 구분 |
| 지점별 보유 재고 수 | inventory | 영화 사본 | 영화 작품 수와 개별 사본 수를 구분 |
| 카테고리별 매출 | payment | 결제 | film_category 연결 시 다중 카테고리에 의한 매출 중복 집계 가능 |
| 미반납 건수 | rental | 대여 | return_date IS NULL 조건 사용 |
| 지점별 대여 건수 | rental | 대여 | 고객의 주 이용 지점과 대여 사본의 소속 지점을 구분 |

### 2-6. 학습 내용

- Grain: 테이블의 한 행이 어떤 업무 단위를 의미하는지 파악하였다.
- Cardinality: PK, FK, UNIQUE 제약조건을 통해 테이블의 논리적 관계를 판단할 수 있다는 것을 이해하였다.
- NULL: NULL이 항상 데이터 품질 문제를 의미하는 것은 아니며, 미반납과 같은 업무 상태를 표현할 수 있다는 것을 확인하였다.
- JOIN: 1:N 관계에서 JOIN을 수행하면 데이터의 그레인이 변경되고, 이에 따라 중복 집계 또는 데이터 누락이 발생할 수 있다는 것을 이해하였다.
- Validation: COUNT, COUNT(DISTINCT), GROUP BY, HAVING 등을 활용하여 스키마상 정의된 관계와 실제 데이터의 관계를 비교하고 검증하였다.
- Metadata: information_schema를 활용하여 테이블 구조, 컬럼의 NULL 허용 여부, 외래키 관계 등을 조회할 수 있다는 것을 학습하였다.

이후 비즈니스 지표를 작성할 때 다음 순서로 진행하고자 한다.

1. 비즈니스 질문 파악
2. 원천 테이블의 그레인 및 관계 확인
3. 집계 대상과 집계 단위 정의
4. JOIN 및 집계 쿼리 작성
5. 중복, 누락 및 집계 결과 검증