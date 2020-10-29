## refactor : 서버 디렉터리 모듈화 작업

---

- sequalize를 위한 models 디렉터리 추가
- 비즈니스 로직 분리를 위한 services 디렉터리 추가
- 공통 요소 메소드 관리를 위한 utils 디렉터리 추가
- 인증 라우터를 위한 routes/auth 디렉터리 추가
- 환경 변수 설정을 위한 config 디렉터리 추가

## dotenv 설정

```
npm install dotenv

require('dotenv').config({ path: './config/.env' });

```

### Router 설정

```

```

### Passport 설정

```jsx
passport.initialize() 
// passport 구동 ( 기본적으로 로그인 세션을 유지하여 서버를 이용해야 하기 때문에
// passport의 세션을 초기화 해주는 과정이 필요함)

passport.session() // passport 세션 연결

```

### Services 분리하기

```

```