## 배경

강사님은 books.description 과 books.summary 칼럼의 타입을 TEXT로 지정하였습니다.

VARCHAR 와 TEXT 의 선택 기준은 칼럼이 8,100 Bytes 를 초과하는 지 여부 입니다. 최근 구입한 서적을 찾아보니, 책 소개글(books.description 이라 판단) 은 1,411 Bytes 였습니다. books.summary 는 훨씬 적은 Bytes 의 칼럼이 삽입될 것입니다.

TEXT 타입 설정 시, 칼럼의 읽기/쓰기 작업마다 필요한 만큼 메모리 할당 및 해제 비용이 더해집니다. 반대로 VARCHAR 타입 설정 시, 메모리 버퍼를 활용할 수 있어서 메모리-디스크 간의 I/O 를 줄일 수 있습니다. 메모리 버퍼는 처음 할당되면, 재사용이 가능하기 때문입니다.

## 추정

DBMS 로 향하는 모든 읽기 작업에서 books 테이블은 큰 비중을 차지 하고 있습니다. 때문에 TEXT 타입 설정은 최소화해야 합니다.

## 참고문헌

> https://medium.com/daangn/varchar-vs-text-230a718a22a1