# 데일리 스크럼 Day3
### Week 2

### IOS

- 공통
    - 한 일
        - 이슈 상세 뷰 SliedeView 구현 및 DragEvent 처리 임시 구현
        - 이슈 상세 뷰 화면 구성 토의

- 윤병휘
    - 한 일
        - 이슈 정보 데이터를 보여주는 영역을 CollectionView ReusableView로 구현하여, 헤더로 추가
        - 댓글 데이터를 보여주는 영역을 CollectionView Cell로 구현하여 추가
        - String을 통하여 생성될 Label의 크기를 예측하는 함수를 구현하여 DynamicHeight 적용

    - 할 일
        - SlideView Drag 이벤트 처리 구현

- 오동건
    - 한 일
        - 이슈 상세 뷰의 슬라이드 뷰 및 레이아웃 추가
        - 기능별로 코드 작성

    - 할 일
        - Label의 넓이 동적 계산
        - 콜렉션 뷰 레이아웃 수정
        - 각 Cell의 처리해야 할 기능 분리

### WEB

- 공통
    - 한 일
        - 클라이언트 환경설정 
        - 컴포넌트 구조 설계

    - 할 일
        - 배포 

- 장준영
    - 한 일
        - Client
            - issueListView 생성
                - issue 목록 화면의 뼈대가 될 view
                - Components에서 Header와 issueListViews 사용
            - Header Component 생성
                - 로그인 화면을 제외한 나머지 화면에서 보여질 header component 생성
            - issueListView 관련 Component 생성
            - FilterButton : 검색창 옆 필터 버튼
            - SearchBar : 이슈 검색창
            - LabelButton : 라벨 버튼
            - MilestoneButton : 마일스톤 버튼
            - MakeIssueButton : 이슈 생성 버튼
            - Issue : 이슈 목록에 나타날 이슈
            - checkboxArea : 체크박스 영역
            - openCheckArea : open, close 확인 아이콘 영역
            - contentArea : 주내용 영역
            - assigneesArea : assignees 아이콘 영역
            - Contents-FilterNav : 이슈 목록위에 필터링 navigation

    - 할 일
        - 배포
        - 이슈 목록 뷰 주요 기능 작성
- 장규영
    - 한 일
        - Server
            - 서버 환경 설정 추가
            - client와의 연동을 위해 서버 port를 5000번으로 수정
            - 다른 도메인 간 자원 공유를 위해 cors 미들웨어 설치
            - http 매개변수 오염 공격으로부터 보호하기 위해 hpp 미들웨어 설치
            - 기타 다양한 보안 설정을 위해 helmet 미들웨어 설치
            - findUserOne 함수를 분리
            - 코드 가독성을 위해 findUserOne 함수를 분리
        - Client
            - 로그인 뷰 디자인 설정
            - loginView 디자인
            - scss 적용을 위한 loginView 디자인 작업
            - assets 디렉터리 추가
            - file-loader로 이미지를 렌더링하기 위한 assets 디렉터리 추가

    - 할 일
        - 로그인 기능 완성
        - 배포

- 박제구
    - 한 일
        - 이슈 생성 View 레이아웃
        - 이슈 생성 View CSS 디자인
        - 생성 Server Router 작업

    - 할 일
        - 배포
        - 이슈 생성 API 구현