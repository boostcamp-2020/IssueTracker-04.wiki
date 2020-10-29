## GitHub OAuth 에 필요한 부분

---

```
Resource Server (GitHub) 
Authorization Server (인증 처리 서버)
```

```
Resource Owner (실제 사용자)
```

```
Client (Issue Tracker의 API Server)
```

## 등록

---

- GitHub Create App 에서 생성
- Client 가 `Resource Server` 에 먼저 등록
- `Client ID`, `Client Secret`, `Authorized redirect URIs` (Resource Server(GitHub)에게 이 URI 로 전달 요청)
- Secret 은 노출 되면 보안 위험

## 인증

---

간략한 인증 과정 

1. `Resource Server` 와 `Client` 는 Client id, Client Secret, Redirect URL 을 갖는다.
2. `Resource Owner` (유저) 가 브라우저 에서 GitHub Login 버튼을 누른다.
3. 브라우저 → `Client` 

    로그인 URL 요청

4. `Client` → 브라우저 

    로그인 URL Redirect 

5. `Resource Owner` (유저) 는 GitHub ID, Password 를 입력한다.
6. `Authorization Server` (GitHub 인증 서버) 에서 체크 한다.
7. 인증이 완료되면 `Authorization Server` → `Client`

     Authorization Code 를 보냄 

8. `Client` → `Resource Server`

    Client id, Client Secret, Authorization Code, Redirect URL(Optional) 보냄

9. `Resource Server` 에서 모두 일치하는지 확인하고 ***Access Token*** 발급
10. `Resource Server` → `Client`

     ***Access Token*** 전달

참고 자료:

[OAuth 인증](https://velog.io/@sonypark/OAuth2-%EC%9D%B8%EC%A6%9D)

1. 사용자가 생활코딩 홈페이지에서 깃허브 로그인 버튼을 누른다.
2. 브라우저는 생활코딩 서버에 `로그인 URL`을 요청한다.
3. 생활코딩 서버에서 `로그인 URL`을 브라우저에 전달한다.
4. 브라우저는 서버에서 받은 `로그인 URL`로 리다이렉트한다.
5. 브라우저에 깃허브 로그인 화면이 뜬다.
6. 사용자는 생활코딩이 요청한 정보(scope) 제공 요청을 승인하고, 자신의 깃허브 아이디와 비밀번호를 입력한다.
7. 깃허브 인증 서버(Auth Server)에서 사용자의 아이디와 비밀번호, 제공할 정보 범위(scope)를 확인한다.
8. 인증이 완료되면 `Authorization Code`를 `redirect_url`에 붙여 보낸다.

    ```
    ex) https://redirect_url?code=199b7af5ea11078ee507
    ```

9. 생활코딩 서버에서는 `Authorization Code`를 받아 `Client ID, Client Secret, Authorization Code` 를 깃허브 OAuth 서버에 보낸다. (redirect_url은 optional)
10. 깃허브 서버는 `Client ID, Client Secret, Authorization Code` 가 모두 일치하는지 확인하고, 모두 일치하면 `AccessToken`을 생활코딩 서버에 보낸다.
11. 생활코딩 서버는 `AccessToken`을 이용해 깃허브의 Resource Server로부터 사용자 정보를 받아온다.

- **전제**
    - Client가 Auth Server로부터 `Client ID`, `Client Secret`, `Redirect URL`을 모두 등록/발급 받은 상태여야 한다.
- **Resource Owner의 승인**
    - Resource Owner가 Auth Server에게 승인 요청을 보낸다.
    - Auth Server가 Resource Owner에게 `Authorization Code`를 보낸다.
    - Resource Owner가 Client에게 `Authorization Code`를 보낸다.
    - Client는 **`Client ID, Client Secret, Redirect URL, Authorization Code`** 네 가지를 모두 갖고 있는 상태이다.
- **Auth Server의 승인**
    - 위 네 가지 정보를 Auth Server에 보낸다. (`Redirect URL`은 optional)
        - `redirect_url`을 보내는 건 선택이다.
        - 하지만 **`Client ID, Client Secret, Authorization Code 세 가지는 꼭 보내야 한다.`**
    - Resource Server는 네 가지 정보가 모두 일치하는지 확인한다.
    - 하나라도 불일치 할 경우 OAuth 로그인은 실패한다.
    - 모두 일치하면 `Access Token`을 발급한다.
        - `Authorization Code` 값은 더 이상 필요없기 때문에 삭제한다.
- **Access Token 발급**
    - 발급 받은 `Access Token`을 통해서 Resource Server의 기능을 이용할 수 있다.
- **Refresh Token**
    - `Access Token`은 cookie처럼 만료 기한이 있다.
    - 따라서 만료가 되면 재발급 받아야한다.
    - 이 때 사용하는 게 `Refresh Token` 이다.
    - 서비스마다 `Refresh Token`을 발급하지 않는 경우도 있고 쓰는 방식도 다르다.
    - `Access Token`은 주로 **세션에 저장**한다.
        - 만료 기한이 짧다.
    - `Refresh Token`은 중요하기 때문에 **DB에 저장**한다.
        - 만료 기한이 길다
    - `Refresh Token`이 동작하는 대략적인 원리 아래 그림과 같다.

## Access token

---

```
Access token : 인증 성공시 발급 받는 토큰
```

- `Resource Serve`의 `AccessToken` 발급 과정

`Resource Server`는 인증이 완료 되었기 때문에 `authorization code`를 삭제하고, (client 에서도 삭제)

`AccessToken` 을 발급함 → `Client` 에게 보내 `Client` 는 `AccessToken` 저장 (In Session)

- 용도

`Access Token` 을 GitHub API 에 요청하여 유저의 정보를 받을 수 있음

클라이언트와 서버에서 동시에 관리 (유효기간 있음)

 

## Refresh token

---

`Refresh token`은 `Access token`에 비해 수명이 길다

`Access token` 은 수명이 있음, 소멸된 토큰이라면 새롭게 `Access token` 을 발급하기 위해 사용

Session 이나 DB에 저장해서 관리 한다

## 작업 내역

1. **인증을 위한 github OAuth 추가**

Passport GitHub 인증을 하는 라우터입니다.

```jsx
app.get(
  '/auth/github',
  passport.authenticate('github', { scope: ['user:email'] })
);

app.get(
  '/auth/github/callback',
  passport.authenticate('github', { failureRedirect: '/login' }),
  function (req, res) {
    res.redirect('/');
  }
);

```

2. **github OAuth 의 사용을 위한 passport 전략 구성**

GitHubStrategy는 'passport-github2'의 Strategy를 설정하는 클래스입니다.

```jsx
passport.use(
  new GitHubStrategy(
    {
      clientID: GITHUB_CLIENT_ID,
      clientSecret: GITHUB_CLIENT_SECRET,
      callbackURL: '<http://localhost:3000/auth/github/callback>',
    },
    function (accessToken, refreshToken, profile, done) {
      console.log(accessToken);
      console.log(profile);
      // User.findOrCreate({ githubId: profile.username }, function (err, user) {
      //   return done(err, user);
      // });
      const err = null;
      const user = profile;
      const info = '인증 성공';
      done(err, user, info);
    }
  )
);

```

3. **Access Token 을 저장 & 관리를 위한 express-session 구성**

GitHub에서 access token을 발급 받아, session에 저장 관리합니다.

```jsx
const session = require('express-session');

passport.serializeUser(function (user, done) {
  done(null, user);
});
passport.deserializeUser(function (obj, done) {
  done(null, obj);
});

app.use(
  session({ secret: 'keyboard cat', resave: false, saveUninitialized: false })
);

app.use(passport.initialize());
app.use(passport.session());

```