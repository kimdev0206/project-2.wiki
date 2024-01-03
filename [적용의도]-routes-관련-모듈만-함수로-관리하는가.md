## 배경

*.route.js 모듈은 함수로 관리합니다.

```js
module.exports = function ({ express, controller }) {
  const router = express.Router();

  router.post("/sign-up", controller.signUp);
  router.post("/log-in", controller.logIn);
  router.post("/reset-password", controller.resetPassword);

  return router;
};
```

이와 다르게, *.controller.js, *.service.js, *.repository.js (이하 *.routes.js와 연쇄되는 모듈들) 은 클래스 객체로 관리합니다. 멤버 변수 활용도가 높기 때문입니다.

```js
module.exports = class UsersController {
  constructor({ service, logger }) {
    this.service = service;
    this.logger = logger;
  }

  // +++ 모든 메서드가 멤버 변수를 사용합니다.
  signUp = () => { }
  logIn = () => { }
  resetPassword = () => { }
};

```

만약 *.route.js 모듈도 클래스 객체로 관리한다면, 멤버 변수가 get 메서드에서만 활용됩니다.

```js
module.exports = class UsersRoute {
  constructor({ express, controller }) {
    this.router = express.Router();
    this.router.post("/sign-up", controller.signUp);
    this.router.post("/log-in", controller.logIn);
    this.router.post("/reset-password", controller.resetPassword);
  }

  get() { return this.router };
  set(router) { this.router = router };
};
```

이로써 routes 관련 모듈은 함수로 관리하게 하였습니다.