### IOS
- IssueListView 가로화면 레이아웃 버그 수정
    - 아이폰 X, 아이폰 11등 노치가 포함된 기기에서 가로모드시, SafetyArea Inset이 존재하여 레이아웃 버그 발생
    - CellWidth설정시 SafetyArea Inset을 계산하여 빼줘야 하였으나, ViewWillTransition 호출시점에서 SafetyArea Inset을 구할 수 없는 어려움을 겪음
    - ViewWillTransition 함수 내에서 cordinator.animate 함수 내에서 애니메이션 되는 시점에서의 SafetyArea Inset을 활용하여 극복!

<img width="760" alt="스크린샷 2020-11-02 오후 8 52 29" src="https://user-images.githubusercontent.com/48614208/97865343-69d22880-1d4d-11eb-8afe-df2173084180.png">

- Login view의 MVC 객체 구분
- ASAuthorizationAppleIDButton을 @IBDesignable 을 사용하여 스토리보드에 적용
- 스토리보드에서 Login view의 레이아웃 수정
  - AppleIDButton 및 버튼을 담고있는 스택 뷰의 레이아웃 수정
<img width="384" alt="Screen Shot 2020-11-02 at 9 05 33 PM" src="https://user-images.githubusercontent.com/18098363/97866365-28427d00-1d4f-11eb-93df-0919fb006a2e.png">

- 내일 계획
  - 이슈 추가 뷰, 이슈 상세 목록 뷰 추가
  - 마크다운 및 서버 API 작업 등 지금 해결하기 힘들거나 어려운 작업은 후순위로 미루자