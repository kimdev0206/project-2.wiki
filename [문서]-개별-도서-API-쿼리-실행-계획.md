## 배경

쿼리가 적절히 사용되는지 비교 분석합니다. 주요 비교 대상 칼럼은 `discountedPrice (할인가)` 와 `discountRate (할인율)` 입니다.

## 결론

조인 방식이 좋은 성능을 기대할 수 있습니다.

## 사전 작업

주 쿼리 가독성을 위해 promotions 와 연관된 테이블은 뷰를 사용합니다.

```sql
CREATE VIEW active_promotions AS
SELECT
  p.id,
  p.discount_rate,
  pu.user_id,
  pc.category_id
FROM
  promotions AS p
LEFT JOIN
  promotion_users AS pu 
  ON p.id = pu.promotion_id
LEFT JOIN
  promotion_categories AS pc 
  ON p.id = pc.promotion_id
WHERE
  (p.start_at IS NULL OR NOW() BETWEEN p.start_at AND p.end_at);
```

## 스칼라 서브쿼리 방식

### 쿼리

```sql
EXPLAIN SELECT 
  CONVERT(ROUND(b.price - b.price * (
    SELECT
      MAX(ap.discount_rate)
    FROM
      active_promotions AS ap
    WHERE
      (
        ap.user_id = 1
        OR b.category_id = ap.category_id
      )
  )), SIGNED) AS discountedPrice,
  (
    SELECT
      MAX(ap.discount_rate)
    FROM
      active_promotions AS ap
    WHERE
      (
        ap.user_id = 1
        OR b.category_id = ap.category_id
      )
  ) AS discountRate  
FROM
  categories AS c
JOIN
  books AS b
  ON c.id = b.category_id
WHERE
  b.id = 643;
```

### 쿼리 실행 계획

- select_type

  DEPENDENT SUBQUERY 가 포함되어 있습니다. 각 서브쿼리가 상위쿼리의 각 행에 대해 실행되는 것을 의미합니다. 이 방식은 서브쿼리의 실행 빈도가 높아져 성능에 부정적인 영향을 미칠 수 있습니다.

  또한, DEPENDENT SUBQUERY 로 인해 "no matching row in const table" 이라는 메시지가 나타날 수 있습니다. 이는 상위쿼리의 결과가 서브쿼리에서 일치하지 않음을 나타내며, 성능에 부정적인 영향을 미칠 수 있습니다.

- 테이블 엑세스

  books 테이블과 categories 테이블에 대해 const 유형을 사용하여 정확한 행을 빠르게 엑세스합니다.

```txt
id|select_type       |table|partitions|type |possible_keys       |key    |key_len|ref           |rows|filtered|Extra                   |
--+------------------+-----+----------+-----+--------------------+-------+-------+--------------+----+--------+------------------------+
 1|PRIMARY           |b    |          |const|PRIMARY,books_ibfk_1|PRIMARY|4      |const         |   1|   100.0|                        |
 1|PRIMARY           |c    |          |const|PRIMARY             |PRIMARY|4      |const         |   1|   100.0|Using index             |
 3|DEPENDENT SUBQUERY|p    |          |ALL  |                    |       |       |              |   2|    75.0|Using where             |
 3|DEPENDENT SUBQUERY|pu   |          |ref  |PRIMARY             |PRIMARY|4      |project-2.p.id|   7|   100.0|Using index             |
 3|DEPENDENT SUBQUERY|pc   |          |ref  |PRIMARY             |PRIMARY|4      |project-2.p.id| 334|   100.0|Using where; Using index|
 2|DEPENDENT SUBQUERY|p    |          |ALL  |                    |       |       |              |   2|    75.0|Using where             |
 2|DEPENDENT SUBQUERY|pu   |          |ref  |PRIMARY             |PRIMARY|4      |project-2.p.id|   7|   100.0|Using index             |
 2|DEPENDENT SUBQUERY|pc   |          |ref  |PRIMARY             |PRIMARY|4      |project-2.p.id| 334|   100.0|Using where; Using index|
```

## 조인 방식

### 쿼리

```sql
EXPLAIN SELECT    
  CONVERT(ROUND(b.price - b.price * MAX(ap.discount_rate)), SIGNED) AS discountedPrice,
  MAX(ap.discount_rate) AS discountRate    
FROM
  books AS b
JOIN
  categories AS c 
  ON c.id = b.category_id
LEFT JOIN
  active_promotions AS ap 
  ON (ap.user_id = 1 OR b.category_id = ap.category_id)
WHERE
  b.id = 643
GROUP BY
  b.id;
```

### 쿼리 실행 계획

- select_type
  
  모든 쿼리가 SIMPLE 로 분류되었습니다. 이는 각 테이블이 독립적으로 조인된다는 것을 의미하며, 조인의 실행 빈도가 감소하여 더 나은 성능을 기대할 수 있습니다.

- 테이블 엑세스
  
  books 테이블과 categories 테이블에 대해 const 유형을 사용하여 정확한 행을 빠르게 엑세스합니다.

```txt
id|select_type|table|partitions|type |possible_keys       |key    |key_len|ref           |rows|filtered|Extra                   |
--+-----------+-----+----------+-----+--------------------+-------+-------+--------------+----+--------+------------------------+
 1|SIMPLE     |b    |          |const|PRIMARY,books_ibfk_1|PRIMARY|4      |const         |   1|   100.0|                        |
 1|SIMPLE     |c    |          |const|PRIMARY             |PRIMARY|4      |const         |   1|   100.0|Using index             |
 1|SIMPLE     |p    |          |ALL  |                    |       |       |              |   2|   100.0|Using where             |
 1|SIMPLE     |pu   |          |ref  |PRIMARY             |PRIMARY|4      |project-2.p.id|   7|   100.0|Using index             |
 1|SIMPLE     |pc   |          |ref  |PRIMARY,category_id |PRIMARY|4      |project-2.p.id| 334|   100.0|Using where; Using index|
```