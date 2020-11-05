## 데일리스크럼 Week2 Day4

### IOS

- 한 일
    - 레이블뱃지 배경 색상에 따른 텍스트 색상 자동 설정
    - panGesture를 활용한 ViewSlide UP/Down Effect
        - SlideView에서 Gesture y좌표 transition만큼 SlideView의 위치 변경
        - 최대 최소값을 설정하여 Gesture를 통한 이동 제한
        - Gesture가 끝났을때 SlideView의 위치를 판단하여 Slide UP/Down
        - Gesture velocity를 판별하여 일정 속도 이상이면 Gesture 방향에 따른 Slide UP/Down
    - 이슈 상세 뷰의 라벨 넓이를 동적으로 계산
    - 이슈 추가/수정 뷰 추가
    - 이슈 추가/수정 시 Context menu의 upload photo menu 추가 (선택한 이미지를 가져오는 기능까지 구현)

- 할 일
    - 더미데이터를 활용한 이슈 상세 데이터 보여주기
    - 로그인페이지 서버 연동
    - 이슈목록 뷰 서버 연동

### WEB

- 공통
    - 한 일


    - 할 일
        - 배포 아키텍쳐 
        - OAuth 문제 해결

- 장준영
    - 한 일
        - Client
            - 전체 이슈 목록을 보여주기 위한 useEffect 작성
            - 이슈 목록을 서버로부터 가져오기 위해 axios 사용
            - axios로 local로 test해서 issue data를 다 가져와서 화면에 나타내줄 수 있는지 확인
            
        - Server
            - issue routes에 issue 목록 get하는 주소 추가
            - service에서 dummy data로 userListGet함수 추가
            - 둘 다 아직 commit X

    - 할 일
    - client
        - issuelist에 unique한 key 값 넣어줘야 함
        - css 설계 및 filterNav 만들기
    - server
        - dummy data 말고 실제 db에서 issue 목록을 가져오도록 코드 작성하기
        - auth 거치도록 issue routes 작성



- 장규영
    - 한 일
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
    - 할 일
        - 깃허브 인증 sid 쿠키가 다른 도메인 간에 공유되지 않아서 인증 구조를 변경할 필요가 있음
        - 다른 페이지 작업을 더 할지 고민 중

- 박제구
    - 한 일
        - NCP 서버 배포
        - Issue 생성 화면 리팩토링
        - Issue 모델 생성 API 
        - 인증 미들웨어 설정

    - 할 일
        - 배포 아키텍쳐
        - 다른 도메인간 인증 처리
        - 이슈 생성 뷰 Label, Asignee, Milestone 모달 구현