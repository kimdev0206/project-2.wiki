## 1. 제약 조건 발동 대상

### 배경

제약 조건을 API 사용 접근만 고려해야하는가 또는 백엔드 개발 접근도 고려해야하는가를 고민하였습니다.

cart_books.count 는 레코드 삽입 시, count 값이 없다면 기본값 1 설정을 제약해두었습니다. 하지만 API 를 통한 DB 접근 시, 제약은 절대 발동하지 않습니다. 다음과 같이 count 값을 필수로 하기 때문입니다. 즉, API 단에서 제약을 해버립니다.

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

만약, 백엔드 개발 접근까지 고려한다면 제약 조건을 남겨두어도 됩니다.

### 결론

소량의 데이터를 직접 쿼리로 접근하는 현재와 달리, 대량의 데이터 입력을 랜덤 데이터 생성 API 로 접근하게 될 것입니다. 따라서 발동되지 않는 본 제약 조건은 적용하지 않았습니다.