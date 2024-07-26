## 의문점

- cors 허용을 Amazon API Gateway 와 Express 두 곳 설정해야 합니다.
- Amazon API Gateway 에서 Access-Control-Allow-Origin 을 한 곳만 적용됩니다. 따라서 사용처에 따라 다른 엔드포인트를 제공해야 합니다.

## 필요성

- [ ] 주문 소거의 시나리오가 필요합니다.
- [x] 추가된 회원에 프로모션 적용이 필요합니다.
- [x] 추가된 도서에 프로모션 적용이 필요합니다.
- [x] 일자가 만료된 프로모션은 주기적으로 연장되어야 합니다.