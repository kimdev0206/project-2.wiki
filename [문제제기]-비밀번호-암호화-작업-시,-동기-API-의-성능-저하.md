## 배경

강의에서 비밀번호 암호화 작업 시, node:crypto API 를 사용합니다. randomBytes API 및 pbkdf2Sync API 를 블로킹-동기 작업으로 잘못 수행합니다. 다수의 요청을 빠르게 받아 운영체제 단에 작업 처리를 걸어두려면, randomBytes API 와 pbkdf2Sync API 작업을 논블로킹-비동기로 수행시켜야 합니다.

다음 코드와 같이 randomBytes API 결과는 pbkdf2Sync API 작업의 인자가 됩니다. 이 과정은 블로킹-동기 작업으로 수행할 수 밖에 없습니다.

```js
const salt = this.randomBytes(this.bufLen).toString("base64");
const hashedPassword = this.pbkdf2Sync(
  param.password,
  salt,
  this.iterations,
  this.bufLen,
  "sha512"
).toString("base64");
```

다음은 randomBytes API 와 pbkdf2Sync API 작업을 논블로킹-비동기로 전환한 코드입니다. randomBytes API 결과가 pbkdf2Sync API 작업의 인자가 되는 과정이 블로킹-동기로 수행됨은 변함없습니다.

```js
// +++ 선언부
randomBytes: util.promisify(crypto.randomBytes),
pbkdf2: util.promisify(crypto.pbkdf2),

// +++ 사용처
const salt = await this.randomBytes(this.bufLen).toString("base64");
const hashedPassword = await this.pbkdf2(
  param.password,
  salt,
  this.iterations,
  this.bufLen,
  "sha512"
).toString("base64");
```

## 증명

이제 Postman 을 통해 비밀번호 초기화 API 에 대한 응답 시간을 알아보겠습니다. 비밀번호 초기화 API 에는 비밀번호 암호화 작업이 포함되어 있습니다.

<table>
<tr>
<th>블로킹-동기</th>
<th>논블로킹-비동기</th>
</tr>
<tr>
<td>

![image](https://github.com/yongki150/project-2-repo/assets/53007747/3c768226-e5b6-4d20-afe0-81eba425fbe7)
</td>
<td>

![image](https://github.com/yongki150/project-2-repo/assets/53007747/305ecc4f-7488-4d57-ba43-0b613063f210)
</td>
</tr>
</table>