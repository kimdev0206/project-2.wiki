## 배경

베스트 셀러 데이터를 위해 필터링 된 도서 목록 API 쿼리를 비교 분석합니다.

```
/api/books/authorized?isBest=true&page=1&limit=10
```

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
  b.id,
  b.title,
  b.img_id AS imgID,
  b.summary,
  b.author,
  b.price,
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
  ) AS discountRate,
  (
    SELECT
      COUNT(*)
    FROM
      likes
    WHERE
      liked_book_id = b.id
  ) AS likes
FROM
  books AS b

  ORDER BY
    likes DESC,
    b.pub_date DESC
LIMIT 10 OFFSET 0;
```

### 쿼리 실행 계획

```txt
id|select_type       |table|partitions|type|possible_keys|key         |key_len|ref           |rows|filtered|Extra                          |
--+------------------+-----+----------+----+-------------+------------+-------+--------------+----+--------+-------------------------------+
 1|PRIMARY           |b    |          |ALL |             |            |       |              | 600|   100.0|Using temporary; Using filesort|
 4|DEPENDENT SUBQUERY|likes|          |ref |likes_ibfk_2 |likes_ibfk_2|4      |project-2.b.id|   1|   100.0|Using index                    |
 3|DEPENDENT SUBQUERY|p    |          |ALL |             |            |       |              |   2|    75.0|Using where                    |
 3|DEPENDENT SUBQUERY|pu   |          |ref |PRIMARY      |PRIMARY     |4      |project-2.p.id|   7|   100.0|Using index                    |
 3|DEPENDENT SUBQUERY|pc   |          |ref |PRIMARY      |PRIMARY     |4      |project-2.p.id| 334|   100.0|Using where; Using index       |
 2|DEPENDENT SUBQUERY|p    |          |ALL |             |            |       |              |   2|    75.0|Using where                    |
 2|DEPENDENT SUBQUERY|pu   |          |ref |PRIMARY      |PRIMARY     |4      |project-2.p.id|   7|   100.0|Using index                    |
 2|DEPENDENT SUBQUERY|pc   |          |ref |PRIMARY      |PRIMARY     |4      |project-2.p.id| 334|   100.0|Using where; Using index       |
```

## JOIN 방식

### 쿼리

```sql
```

```txt
```