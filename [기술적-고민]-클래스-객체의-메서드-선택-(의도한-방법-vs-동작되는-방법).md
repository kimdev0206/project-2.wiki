## 배경

클래스 객체에서 일반함수 축약형을 메서드로 사용하면, 프로토타입 메서드로 작동합니다.

클래스 객체에서 화살표 함수를 메서드로 사용하면, 인스턴스 메서드로 작동합니다. 다수의 인스턴스를 유지할 때, 필요합니다.

다음과 같은 클래스 객체는, 하나의 인스턴스만 유지하면 됩니다. 즉, 일반함수 축약형을 메서드로 사용해야합니다.

```js
// +++ /controllers/users.controller.js
module.exports = class UsersController {
  constructor({ service, logger }) {
    this.service = service;
    this.logger = logger;
  }

  async signUp(_, res) {
    try {
     ...
    } catch (err) {
      this.logger.err(err.message);
      ...
    }
  }
};


// +++ controllers/index.js
const UsersController = require("./users.controller");
...

const usersController = new UsersController({
  service: services.usersService,
  logger,
});
...
```

하지만, 멤버변수를 찾지 못합니다.

```bash
C:\dev\programmers-dev-course\project-2-repo\src\controllers\users.controller.js:19
      this.logger.err(err.message);
           ^

TypeError: Cannot read properties of undefined (reading 'logger')
```

화살표 함수를 메서드로 사용하면, 정상 작동합니다.

```js
module.exports = class UsersController {
  constructor({ service, logger }) {
    this.service = service;
    this.logger = logger;
  }

  signUp = async (_, res) => {
    try {
      ...
    } catch (err) {
      this.logger.err(err.message);
      ...
    }
  };
};
```

이렇듯 **의도한 바와 동작되는 바가 달라질 때, 어떤 선택을 해야하는지 고민입니다.** 현재로서 화살표 함수를 선택해야만 동작이 되어서 어쩔 수 없는 선택을 했습니다. 하지만 이 선택이 좋지 않다는 의견은 뒷받침되고 있습니다.

> NOTE:
> 
> Arrow functions for methods are not recommended because this will create the method as a value and the methods will be re-created for each instance.
> 
> 번역: 메서드에 대한 화살표 함수는 메서드가 값으로 생성되고 각 인스턴스에 대해 메서드가 다시 생성되므로 권장되지 않습니다.
> 
> 링크: https://stackoverflow.com/questions/71094583/cannot-read-properties-of-undefined-javascript-class#comment132451314_71103819

<br/>
<br/>

여담으로, 함수 객체에 일반함수 축약형을 메서드로 사용하면, 프로토타입 메서드를 사용한다는 의도와 동작이 일치됩니다.

```js
// +++ /controllers/users.controller.js
module.exports = ({ service, logger }) => {
  return {
    signUp,
  };

  async signUp(_, res) {
    try {
     ...
    } catch (err) {
      this.logger.err(err.message);
      ...
    }
  };
}

// +++ controllers/index.js
const makeUsersController = require("./users.controller");
...

const usersController = makeUsersController({
  service: services.usersService,
  logger,
});
...
```

## 결론

각 메서드를 다른 측면으로 재 정의해보았습니다. 프로토타입 메서드는 다수의 인스턴스에서 공유하는 멤버 변수가 필요할 때 사용합니다. 인스턴스 메서드는 다수의 인스턴스에서 공유하지 않는 멤버 변수가 필요할 때 사용합니다.

이러한 측면으로 보면, 현재와 같이 하나의 인스턴스만 유지하는 상황에서 인스턴스 메서드를 사용하는 것이 자연스러워집니다.

즉, 화살표 함수를 메서드로 사용하는 의도가 타당해졌습니다.