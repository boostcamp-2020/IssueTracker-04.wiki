### WEB

#### 이번주 계획 작성

- 이번주 목표
    - 리액트 공부하기
    - UI 컴포넌트 분석 및 문서화
    - 배포
        - AWS, NCP, Docker, S3 사용 여부 결정
        - travis ci 를 활용한 자동화 배포를 할지 의논
    - 로그인 마무리
        - SERVER API 배포 및 IOS와 통신 확인하기
    - 이슈 목록 (조회)
        - 테이블 다중 조인하여 데이터 가공
        - 이슈 목록 필터 (간략하게)
    - 이슈 상세화면 (생성, 조회)
    - 새로운 이슈 생성 (생성)
        - 마크다운 (기본적인 구조만 잡아두고 디테일한 작업은 스프린트 3주에 처리)
        - 이미지 (URL 전송으로 처리하는 방법을 고안하여 스프린트 3주에 처리)

- 다음주 목표
    - 테스트 코드 작성하기
        - JEST 등 툴 정하기
        - travis CI, 깃헙 액션
    - 자동 배포
        - 깃헙 액션 자동배포 테스트
    - 디테일 작업
        - 마크다운 처리
        - 이미지 처리

#### 이번주 작업 이슈 추가 작성

#### server

- GitHub login 마무리
 
    - github login api 완성
    - work flow : 깃헙 로그인 -> db 검사 -> (유저 없을시 회원가입) -> 로그인
    - session 생성 확인
    - logout -> 세션삭제 및 쿠키삭제

#### client

- React 환경설정

    - CRA 없이 리액트 개발환경 구축
        - 학습을 위해 CRA를 사용하지 않고 React 환경을 구축
        - 트랜스파일링을 위한 Babel 설정
        - 번들링을 위한 Webpack 설정
        - React 라이브러리 사용을 위한 React, React-DOM 설치

    - 참고 사이트 : 
        1) https://velog.io/@ksh4820/CRA-%EC%97%86%EC%9D%B4-React-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0
        2) https://jeonghwan-kim.github.io/series/2020/01/02/frontend-dev-env-webpack-intermediate.html

- loginView 레이아웃 설정
    - 모듈화를 위한 디렉터리 구조 설정
    - 레이아웃을 위한 jsx 작성
    - 디자인을 위한 scss연동 확인

#### Client Component

- Root
    - App
        - loginPage
         
![](https://i.imgur.com/m3M95Xm.png)