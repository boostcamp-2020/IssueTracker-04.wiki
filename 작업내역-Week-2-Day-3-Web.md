#### 목표!
- 라우팅
- Express 배포
- 로그인 마무리
- 이슈생성 마무리
- 이슈목록 GET 


#### 공통사항
- APP.js에서 Page Routing
    - 참고 자료 : https://www.daleseo.com/react-router-nested/

#### 장준영
- client
    - 전체 이슈 목록을 보여주기 위한 useEffect 작성
    - 이슈 목록을 서버로부터 가져오기 위해 axios 사용
        - axios로 local로 test해서 issue data를 다 가져와서 화면에 나타내줄 수 있는지 확인
        - issuelist에 unique한 key 값 넣어줘야 함


- server
    - issue routes에 issue 목록 get하는 주소 추가
    - service에서 dummy data로 userListGet함수 추가
    - 둘 다 아직 commit X
    - 
- 내일 해야 할 일
    - client
        - issuelist에 unique한 key 값 넣어줘야 함
        - css 설계 및 filterNav 만들기
    - server
        - dummy data 말고 실제 db에서 issue 목록을 가져오도록 코드 작성하기
        - auth 거치도록 issue routes 작성
    


#### 장규영
- OAuth 링크
    - a 링크를 통해 github 로그인
    - a 링크 주소는 redirect 주소를 포함함
    - redirect 주소를 user session에 저장
    - 참고 자료: https://stackoverflow.com/questions/51922787/google-api-redirection-with-passport

- server
    - chore : babel-polyfill 설정 추가
      - async await 호환을 위한 webpack babel-polyfill 설정 추가
    - feat : axios 모듈 테스트
      - 서버와 통신을 위해 axios 모듈 추가
    - feat : GitHub OAuth 연동 완료
      - webpack.config.js 충돌 해결
      - GitHub 인증 후 클라이언트로 돌아오기 위해 redirect 주소를 a 링크에 추가
      - axios 대신 a 링크를 통해 GitHub OAuth 처리
      - 주석 제거

- client
    - feat : GitHub Oauth API 완성
      - 클라이언트 페이지로 redirect 하기 위한 gitRedirect 미들웨어 추가
      - query로 받은 redirect 주소를 req.session에 저장

    - refactor : services auth 비즈니스 로직 리팩토링
      - 인증 부분의 코드 가독성을 위해 createSession 분리
      - createSession 메소드와 관련된 메소드 예외처리
      - sequelize sync의 logging 출력하지 않게 설정

    - feat : isLogged, isNotLogged 미들웨어 추가
      - 라우터 접근 제한을 위한 isLogged, isNotLogged 미들웨어 추가
      - status code 관리를 위한 config/statusCode.js 파일 추가

#### 박제구
- NCP server 배포
    - 서버 기본 정보
    ![](https://i.imgur.com/JzMQvtp.png)
    
    - ACG 설정
    ![](https://i.imgur.com/C5Dd9t7.png)

    - 공인 IP 설정
    
    - PM2 설치

    - git clone & pm2 로 서버 배포

- Client 
    - Axios 를 통한 IssueCreate 생성코드 리팩토링

- Server
    - Issue 모델 데이터 create 구현
        - MySQL DATETIME 필드 new Date() 사용
        - flag = 1 로 기본값 지정 (이슈 오픈)
    
    - Middleware 설정 (다른 도메인으로 인증 실패...)