## 1. 제약 조건 발동 대상

### 배경

제약 조건을 API 사용 접근만 고려해야하는가 또는 직접 쿼리 작성 접근도 고려해야하는가를 고민하였습니다. 

고민을 하게 된 두 가지 사례가 있습니다.

첫째, cart_books.count 칼럼에 기본값 1 제약 조건을 주어야 하는가 입니다. API 사용 접근 시, cart_books.count 값을 필수로 하는 API 단의 제약으로 인해 기본값 1 제약 조건이 발동될 경우가 없습니다. 또는 직접 쿼리 작성 접근도 고려해서, cart_books.count 값을 누락하는 경우를 대비하여 기본값 1 제약 조건을 설정할 수 있습니다.

```js
insertCartBook = async (param) => {
  const pool = await this.database.pool;
  const query = `
    INSERT INTO cart_books
      (book_id, user_id, count)
    VALUES
      (?, ?, ?);
  `;

  const values = [param.bookID, param.userID, param.count];
  await pool.query(query, values);
};
```

둘째, orders 테이블의 user_id 와 delivery_id 를 UNIQUE 키 설정을 해야하는가 입니다. API 사용 접근 시, deliveries.id 가 가상키로 채번 된 후, orders.delivery_id 삽입을 트랜잭션 처리하기 때문에 중복 레코드 삽입은 발생하지 않습니다. 또는 직접 쿼리 작성 접근도 고려해서, UNIQUE 키 설정할 수 있습니다. 이때 사용하지 않는 인덱스 테이블을 생성하므로 단점이 생깁니다.

```text
Field          |Type       |Null|Key|Default|Extra            |
---------------+-----------+----+---+-------+-----------------+
id             |int        |NO  |PRI|       |auto_increment   |
user_id        |int        |NO  |MUL|       |                 |
delivery_id    |int        |NO  |MUL|       |                 |
main_book_title|varchar(45)|NO  |   |       |                 |
total_price    |int        |NO  |   |       |                 |
total_count    |int        |NO  |   |       |                 |
created_at     |timestamp  |NO  |   |now()  |DEFAULT_GENERATED|
```

### 결론

소량의 데이터를 직접 쿼리로 접근하는 현재와 달리, 대량의 데이터 입력을 랜덤 데이터 생성 API 로 접근하게 될 것입니다. 즉, 직접 쿼리로 접근하는 경우는 사라지므로  발동되지 않는 제약 조건은 적용하지 않았습니다.