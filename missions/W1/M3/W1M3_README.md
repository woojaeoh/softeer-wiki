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




## 3. STEP 0 - 진단 문제

SQL 기초 문법에 대한 이해도를 확인하기 위해 다섯 가지 진단 문제를 풀이하였다. 직접 작성한 쿼리와 수정한 쿼리를 비교하여 부족한 개념을 정리하였다.

### Q1. 활성 고객만 조회하고 성(last_name), 이름(first_name) 순으로 정렬한다.

#### 처음 작성한 쿼리

```sql
SELECT COUNT(DISTINCT c)
FROM customer AS c
WHERE c.active = 1
ORDERBY last_name, first_name;
```

#### 수정한 쿼리

```sql
SELECT c.*
FROM customer AS c
WHERE c.active = 1
ORDER BY c.last_name, c.first_name;
```

#### 잘못된 부분

- 고객 정보를 조회하는 문제임에도 고객 수를 집계하는 COUNT 함수를 사용하였다.
- DISTINCT의 대상으로 컬럼이 아닌 테이블 별칭을 사용하였다.
- ORDER BY의 띄어쓰기를 누락하였다.

#### 헷갈렸던 개념: 일반 조회와 집계의 차이

| 문법 | 의미 |
|---|---|
| SELECT c.* | 고객 테이블의 모든 컬럼 조회 |
| COUNT(*) | 전체 행의 개수 조회 |
| COUNT(customer_id) | NULL이 아닌 customer_id의 개수 조회 |
| COUNT(DISTINCT customer_id) | 중복을 제거한 고객 ID의 개수 조회 |

문제가 요구하는 것이 레코드 자체의 조회인지, 레코드의 개수에 대한 집계인지 먼저 구분해야 한다.

- 원천 그레인: 고객 한 명
- 결과 그레인: 활성 고객 한 명

---

### Q2. 대여료(rental_rate)가 4 이상인 영화의 제목과 등급(rating)을 조회한다.

#### 작성한 쿼리

```sql
SELECT f.title, f.rating
FROM film AS f
WHERE f.rental_rate >= 4;
```

#### 풀이 결과

별도의 수정 없이 올바르게 작성하였다.

SELECT를 통해 필요한 컬럼을 지정하고, WHERE를 사용하여 조건을 만족하는 영화만 조회하였다.

- 원천 그레인: 영화 한 편
- 결과 그레인: 대여료가 4 이상인 영화 한 편

---

### Q3. film을 등급별로 묶어 영화 수와 평균 대여료를 조회한다.

#### 처음 작성한 쿼리

```sql
SELECT COUNT(*) AS 영화수, AVG(rental_rate)
FROM film AS f
GROUPBY rating;
```

#### 수정한 쿼리

```sql
SELECT
    f.rating,
    COUNT(*) AS film_count,
    AVG(f.rental_rate) AS avg_rental_rate
FROM film AS f
GROUP BY f.rating;
```

#### 잘못된 부분

- GROUP BY의 띄어쓰기를 누락하였다.
- 집계 기준인 rating을 SELECT에 포함하지 않았다.
- 집계 결과가 어떤 등급에 대한 결과인지 확인하기 어려웠다.

#### 헷갈렸던 개념: GROUP BY와 집계 결과의 그레인

GROUP BY는 동일한 값을 가진 레코드를 하나의 그룹으로 묶는다. 이후 COUNT, SUM, AVG 등의 집계 함수를 사용하여 각 그룹에 대한 결과를 계산할 수 있다.

예를 들어 다음과 같은 영화 데이터가 있다고 가정한다.

| rating | rental_rate |
|---|---:|
| G | 2.99 |
| PG | 4.99 |
| G | 4.99 |
| PG | 2.99 |

rating을 기준으로 GROUP BY를 수행하면 다음과 같은 결과가 생성된다.

| rating | film_count | avg_rental_rate |
|---|---:|---:|
| G | 2 | 3.99 |
| PG | 2 | 3.99 |

GROUP BY를 수행하면 결과 데이터의 그레인이 변경된다.

- 원천 그레인: 영화 한 편
- 결과 그레인: 영화 등급 하나

집계 기준 컬럼을 SELECT에 반드시 포함해야 하는 것은 아니지만, 결과의 의미를 명확하게 파악할 수 있도록 함께 출력하는 것이 좋다.

---

### Q4. customer와 store를 JOIN하여 고객 이름, 이메일, 소속 매장 번호를 조회한다.

#### 처음 작성한 쿼리

```sql
SELECT c.firstname + c.lastname, c.email, s.store_id
FROM customer AS c
INNER JOIN store AS s;
```

#### 수정한 쿼리

```sql
SELECT
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.email,
    s.store_id
FROM customer AS c
INNER JOIN store AS s
    ON c.store_id = s.store_id;
```

#### 잘못된 부분

- JOIN 대상 테이블은 올바르게 선택했지만, 두 테이블을 연결할 ON 조건을 누락하였다.
- MySQL에서 문자열을 결합할 때 산술 연산자인 +를 사용하였다.
- 실제 컬럼명인 first_name과 last_name을 정확하게 작성하지 않았다.

#### 헷갈렸던 개념 1: JOIN 조건과 카디널리티

customer와 store는 N:1 관계이다.

- customer.store_id: FK
- store.store_id: PK

따라서 두 컬럼을 기준으로 JOIN해야 한다.

```sql
ON c.store_id = s.store_id
```

MySQL에서 JOIN 조건 없이 INNER JOIN을 수행하면 카테시안 곱(Cartesian Product)이 발생할 수 있다.

고객이 599명이고 지점이 2개인 경우 다음과 같은 차이가 발생한다.

| JOIN 방식 | 예상 결과 행 수 |
|---|---:|
| ON 조건이 없는 INNER JOIN | 1,198 |
| 올바른 ON 조건이 있는 INNER JOIN | 599 |

JOIN을 수행할 때는 단순히 필요한 테이블을 선택하는 것뿐만 아니라 PK, FK, 카디널리티 및 JOIN 이후의 그레인을 함께 고려해야 한다.

#### 헷갈렸던 개념 2: 문자열 결합

MySQL에서 + 연산자는 숫자 덧셈에 사용된다. 문자열을 결합하려면 CONCAT() 함수를 사용해야 한다.

```sql
CONCAT(first_name, ' ', last_name)
```

#### 추가로 알게 된 점

customer 테이블에 이미 store_id가 저장되어 있으므로 이번 문제에서 요구하는 정보는 customer 테이블만으로도 조회할 수 있다.

```sql
SELECT
    CONCAT(first_name, ' ', last_name) AS customer_name,
    email,
    store_id
FROM customer;
```

하지만 JOIN 문법과 테이블 간 관계를 학습하기 위한 문제이므로 INNER JOIN을 사용하였다.

실무에서는 필요한 데이터가 하나의 테이블에 이미 존재한다면 불필요한 JOIN을 피할 수 있다.

- 원천 그레인: 고객 한 명, 지점 한 개
- 결과 그레인: 소속 지점 정보가 포함된 고객 한 명

---

### Q5. 평균 대여료보다 대여료가 높은 영화를 조회한다.

#### 처음 작성한 쿼리

```sql
SELECT f.title
FROM film AS f
WHERE avg_rental_rate < f.rental_rate
GROUPBY f.rental_rate AS avg_rental_rate;
```

#### 수정한 쿼리

```sql
SELECT
    f.title,
    f.rental_rate
FROM film AS f
WHERE f.rental_rate > (
    SELECT AVG(rental_rate)
    FROM film
);
```

#### 잘못된 부분

- 전체 영화의 평균 대여료를 구하는 AVG 집계 과정이 존재하지 않았다.
- 그룹화가 필요하지 않은 문제에서 GROUP BY를 사용하였다.
- GROUP BY에서 AS를 사용하여 새로운 집계 결과를 정의하려고 하였다.
- 아직 정의되지 않은 avg_rental_rate를 WHERE에서 참조하였다.

#### 헷갈렸던 개념 1: GROUP BY와 전체 집계의 차이

이번 문제는 영화들을 특정 기준으로 그룹화하는 것이 목적이 아니었다.

전체 영화의 평균 대여료를 하나의 값으로 계산하고, 각각의 영화 대여료와 비교해야 한다.

따라서 다음과 같이 문제를 단계별로 분리할 수 있다.

1. 전체 영화의 평균 대여료를 계산한다.
2. 각 영화의 대여료를 전체 평균 대여료와 비교한다.
3. 전체 평균보다 대여료가 높은 영화만 조회한다.

#### 헷갈렸던 개념 2: 서브쿼리

서브쿼리는 하나의 SQL문 내부에 포함된 또 다른 SQL문이다.

이번 문제에서는 전체 평균 대여료를 계산하는 쿼리의 결과를 외부 쿼리의 WHERE 조건으로 활용하였다.

```sql
SELECT AVG(rental_rate)
FROM film;
```

위 쿼리는 하나의 값을 반환하는 스칼라 서브쿼리(Scalar Subquery)로 사용할 수 있다.

- 원천 그레인: 영화 한 편
- 서브쿼리 결과: 전체 영화에 대한 평균 대여료 하나
- 최종 결과 그레인: 평균 대여료보다 대여료가 높은 영화 한 편

---

### 3-1. 헷갈렸던 SQL 핵심 개념 정리

#### SQL의 논리적 실행 순서

SQL은 작성하는 순서와 논리적으로 처리되는 순서가 다르다.

| 실행 순서 | 문법 | 역할 |
|---:|---|---|
| 1 | FROM / JOIN | 대상 테이블 결정 및 데이터 결합 |
| 2 | WHERE | 개별 행 필터링 |
| 3 | GROUP BY | 데이터를 그룹으로 분리하고 집계 |
| 4 | HAVING | 그룹 집계 결과에 대한 필터링 |
| 5 | SELECT | 최종 출력 컬럼 및 표현식 결정 |
| 6 | ORDER BY | 결과 정렬 |
| 7 | LIMIT | 반환할 행 수 제한 |

실제 물리적인 쿼리 실행 순서는 DBMS의 옵티마이저에 의해 변경될 수 있다.

WHERE는 GROUP BY와 SELECT보다 논리적으로 먼저 처리되기 때문에 아직 계산되지 않은 집계 결과나 SELECT에서 정의한 별칭을 일반적으로 사용할 수 없다.

#### WHERE와 HAVING의 차이

| 구분 | WHERE | HAVING |
|---|---|---|
| 필터링 대상 | 개별 행 | 그룹 |
| 처리 시점 | 그룹화 이전 | 그룹화 이후 |
| 대표적인 사용 목적 | 원천 데이터 조건 필터링 | 집계 결과 조건 필터링 |

```sql
-- 개별 영화의 대여료를 기준으로 필터링
SELECT *
FROM film
WHERE rental_rate >= 4;
```

```sql
-- 영화 등급별 평균 대여료를 기준으로 필터링
SELECT
    rating,
    AVG(rental_rate) AS avg_rental_rate
FROM film
GROUP BY rating
HAVING AVG(rental_rate) >= 3;
```

#### 비즈니스 질문에 따른 SQL 문법 선택

| 비즈니스 질문 | 필요한 SQL 문법 |
|---|---|
| 조건을 만족하는 영화 조회 | SELECT, WHERE |
| 전체 영화 수 | COUNT |
| 전체 영화의 평균 대여료 | AVG |
| 등급별 영화 수 및 평균 대여료 | GROUP BY, COUNT, AVG |
| 평균 대여료가 3 이상인 등급 | GROUP BY, AVG, HAVING |
| 전체 평균보다 대여료가 높은 영화 | 서브쿼리, AVG, WHERE |
| 고객과 소속 지점 정보 조회 | JOIN, ON |

### 3-2. 진단 문제 풀이 결과

| 문제 | 핵심 학습 문법 | 최초 풀이 평가 | 개선한 부분 |
|---|---|---|---|
| Q1 | WHERE, ORDER BY | 부분 정답 | 일반 조회와 집계 구분 |
| Q2 | SELECT, WHERE | 정답 | 별도 수정 없음 |
| Q3 | GROUP BY, AVG, COUNT | 거의 정답 | 집계 기준 컬럼 출력 및 문법 수정 |
| Q4 | INNER JOIN | 부분 정답 | ON 조건과 문자열 결합 |
| Q5 | 서브쿼리, AVG | 개념 보완 필요 | 전체 집계와 서브쿼리 활용 |

### 3-3. 학습 및 느낀 점

- 문제에서 필요한 테이블을 선택하고 WHERE, GROUP BY, JOIN 등의 문법을 선택하는 방향은 대체로 올바르게 판단하였다.
- 일반 데이터 조회와 집계 쿼리를 명확하게 구분하지 못하는 부분이 있었다.
- JOIN을 수행할 때 테이블 간 관계뿐만 아니라 실제 연결 조건과 결과 행 수를 고려해야 한다는 것을 다시 확인하였다.
- GROUP BY는 단순히 집계 함수를 사용하기 위해 필요한 문법이 아니라, 특정 기준으로 집계 단위를 변경하기 위해 사용하는 문법이라는 것을 이해하였다.
- 전체 평균과 개별 레코드를 비교해야 하는 상황에서 서브쿼리를 활용할 수 있다는 것을 학습하였다.
- SQL의 작성 순서와 논리적 실행 순서를 구분하여 이해할 필요가 있다는 것을 느꼈다.

이후 STEP 1부터는 쿼리를 작성하기 전에 비즈니스 질문과 목표 그레인을 먼저 정의하고, 필요한 SQL 문법을 선택한 뒤 결과를 검증하는 방식으로 진행하고자 한다.

