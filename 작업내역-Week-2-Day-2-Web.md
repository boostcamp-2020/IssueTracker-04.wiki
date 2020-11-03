### WEB

- root
    - App
        - LoginPage
        - IssueListPage
        - IssueDetailPage
        - IssueCreatePage
        - LabelListPage
        - MilestoneListPage

- Client
    - alias 설정
    - Prettier, EsLint 설정
    - Proxy 설정
    - 각자 뷰 작업


- Server
    - (CORS 설정)
    - Port 변경
    - 추후: hpp, Helmet 모듈 보안 설정
    - 추후: 배포 상의

- 분업
    - login View & Server 연동 규영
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
                -  loginView 디자인
                   - scss 적용을 위한 loginView 디자인 작업
                - assets 디렉터리 추가
                  - file-loader로 이미지를 렌더링하기 위한 assets 디렉터리 추가




    - 이슈목록 View 준영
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
    - 이슈생성 View 제구
        - Client 
            - IssueCreateView Components & CSS 작업
                - Titles : 제목입력 창
                - Contents : 내용입력 창
                - Cancels : 취소 버튼
                - SubmitButton : 제출 버튼
                - Assignees : Assignees
                - Labels : Labels
                - Milestones : Milestones
        - Server
            - issue Create 라우팅 구조 설정

- 진행에 어려웠던 점
    - 서버에서 github 인증 후 redirect 되는 점 때문에 CORS 문제가 해결되지 않음
