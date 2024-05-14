## 배경

서브쿼리가 적절히 사용되는 지 상대적으로 비교해봅니다. 

서브쿼리로 도출되는 데이터는 `discountedPrice (할인가)`, `likes (좋아요 수)`, `liked(좋아요 여부)` 입니다. 

- `discountedPrice (할인가)` 는 서브쿼리의 결과가 다양한 값으로 변하는 경우 입니다.
- `likes (좋아요 수)` 는 서브쿼리 결과가 자주 변경되는 경우 입니다.

## 스칼라 서브쿼리

### 쿼리

```sql
EXPLAIN SELECT
  b.id,
  b.title,
  c.id AS categoryID,
  c.category,
  b.img_id AS imgID,
  b.form,
  b.isbn,
  b.summary,
  b.detail,
  b.author,
  b.pages,
  b.contents,
  b.price,
  CONVERT(ROUND(b.price - b.price * (
    SELECT	
      MAX(p.discount_rate)
    FROM
      promotions AS p
    LEFT JOIN
      promotion_users AS pu
      ON p.id = pu.promotion_id
    LEFT JOIN
      promotion_categories AS pc
      ON p.id = pc.promotion_id
    WHERE
      (
        p.start_at IS NULL
        OR NOW() BETWEEN p.start_at AND p.end_at
      )
      AND
      (
        pu.user_id = 1
        OR b.category_id = pc.category_id
      )
  )), SIGNED) AS discountedPrice,
  (
    SELECT	
      MAX(p.discount_rate)
    FROM
      promotions AS p
    LEFT JOIN
      promotion_users AS pu
      ON p.id = pu.promotion_id
    LEFT JOIN
      promotion_categories AS pc
      ON p.id = pc.promotion_id
    WHERE
      (
        p.start_at IS NULL
        OR NOW() BETWEEN p.start_at AND p.end_at
      )
      AND
      (
        pu.user_id = 1
        OR b.category_id = pc.category_id
      )
  ) AS discountRate,
  b.count,
  (
    SELECT
      COUNT(*)
    FROM
      likes
    WHERE
      liked_book_id = b.id
  ) AS likes,
  (
    SELECT EXISTS (
      SELECT
        *
      FROM
        likes
      WHERE
        user_id = 1
        AND liked_book_id = b.id
    )
  ) AS liked,
  b.pub_date AS pubDate
FROM
  categories AS c
JOIN
  books AS b
  ON c.id = b.category_id
WHERE
  b.id = 643;
```

### 쿼리 실행 계획

```txt
id|select_type       |table|partitions|type |possible_keys       |key         |key_len|ref           |rows|filtered|Extra                         |
--+------------------+-----+----------+-----+--------------------+------------+-------+--------------+----+--------+------------------------------+
 1|PRIMARY           |b    |          |const|PRIMARY,books_ibfk_1|PRIMARY     |4      |const         |   1|   100.0|                              |
 1|PRIMARY           |c    |          |const|PRIMARY             |PRIMARY     |4      |const         |   1|   100.0|                              |
 6|DEPENDENT SUBQUERY|     |          |     |                    |            |       |              |    |        |no matching row in const table|
 4|DEPENDENT SUBQUERY|likes|          |ref  |PRIMARY,likes_ibfk_2|likes_ibfk_2|4      |const         |   1|   100.0|Using index                   |
 3|DEPENDENT SUBQUERY|p    |          |ALL  |                    |            |       |              |   2|    75.0|Using where                   |
 3|DEPENDENT SUBQUERY|pu   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id|   7|   100.0|Using index                   |
 3|DEPENDENT SUBQUERY|pc   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id| 334|   100.0|Using where; Using index      |
 2|DEPENDENT SUBQUERY|p    |          |ALL  |                    |            |       |              |   2|    75.0|Using where                   |
 2|DEPENDENT SUBQUERY|pu   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id|   7|   100.0|Using index                   |
 2|DEPENDENT SUBQUERY|pc   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id| 334|   100.0|Using where; Using index      |
```

## 인라인 뷰

### 쿼리

```sql
EXPLAIN SELECT
    b.id,
    b.title,
    c.id AS categoryID,
    c.category,
    b.img_id AS imgID,
    b.form,
    b.isbn,
    b.summary,
    b.detail,
    b.author,
    b.pages,
    b.contents,
    b.price,
    CONVERT(ROUND(b.price - b.price * COALESCE(MAX(p.discount_rate), 0)), SIGNED) AS discountedPrice,
    COALESCE(MAX(p.discount_rate), 0) AS discountRate,
    b.count,
    (SELECT COUNT(*) FROM likes WHERE liked_book_id = b.id) AS likes,
    (SELECT EXISTS (SELECT 1 FROM likes WHERE user_id = 1 AND liked_book_id = b.id)) AS liked,
    b.pub_date AS pubDate
FROM
    books AS b
JOIN
    categories AS c ON c.id = b.category_id
LEFT JOIN
    promotions AS p ON (p.start_at IS NULL OR NOW() BETWEEN p.start_at AND p.end_at)
LEFT JOIN
    promotion_users AS pu ON p.id = pu.promotion_id AND pu.user_id = 1
LEFT JOIN
    promotion_categories AS pc ON p.id = pc.promotion_id AND b.category_id = pc.category_id
WHERE
    b.id = 643
GROUP BY
    b.id;
```

### 쿼리 실행 계획

```txt
id|select_type       |table|partitions|type  |possible_keys       |key         |key_len|ref                 |rows|filtered|Extra                         |
--+------------------+-----+----------+------+--------------------+------------+-------+--------------------+----+--------+------------------------------+
 1|PRIMARY           |b    |          |const |PRIMARY,books_ibfk_1|PRIMARY     |4      |const               |   1|   100.0|                              |
 1|PRIMARY           |c    |          |const |PRIMARY             |PRIMARY     |4      |const               |   1|   100.0|                              |
 1|PRIMARY           |p    |          |ALL   |                    |            |       |                    |   2|   100.0|Using where                   |
 1|PRIMARY           |pu   |          |eq_ref|PRIMARY,user_id     |PRIMARY     |8      |project-2.p.id,const|   1|   100.0|Using index                   |
 1|PRIMARY           |pc   |          |ref   |PRIMARY,category_id |category_id |8      |const,project-2.p.id| 334|   100.0|Using where; Using index      |
 4|DEPENDENT SUBQUERY|     |          |      |                    |            |       |                    |    |        |no matching row in const table|
 2|DEPENDENT SUBQUERY|likes|          |ref   |PRIMARY,likes_ibfk_2|likes_ibfk_2|4      |const               |   1|   100.0|Using index                   |
```