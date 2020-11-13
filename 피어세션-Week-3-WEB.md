# 2020.11.13 (금)
## 참가인원
- **4팀**: `J085 박제구`, `J174 장규영`,   `J176 장준영`, 
- **11팀**: `J001 강경수`, `J189 조민재`, `J192 조정혜`

<br><br>

## 🕸︎ WEB
### Q. 질의응답
- iOS에서 key-value를 전달할 때, key 값이 다르게 들어오지 않았는지?
    - { "ids" : [12,13] } 의 형태를 예상했는데, 들어온 값은 { "ids[]" : [12,13] }이었습니다.
    - 또 1개가 들어올 때에는 ids[]:12 로 들어왔습니다.
    - {issue_no: 1, labels:[1,2,3,]} -> 배열 전달 가능했었습니다.

    - "{issue:1, issue_title:"asd"}":""
        - 추가 질문 : iOS 쪽에서 헤더를 추가함으로 해결하셨다고 했는데, 그게 어떤 헤더였는지 아시나요?
        - content-type application/json 의 순서가 바뀌었던 issue 였습니다.
    


- cors 문제는 어떻게 해결했는지?
    - patch method 쓰신거 있는지 ? 11팀은 patch만 이슈 발생했어요
    - cors option에 { credential : true } 추가

- 서버 쪽 API test는 진행했는지?
    - GET, POST 외의 테스트는 어떻게 진행해야 하는지?
    - 테스트를 위한 전용 DB 생성?
    - Google 검색 -> Server API Testing 툴

- 자동 테스팅? 배포?
    - 깃헙 액션, 트래비스
    - ??? 어렵.. 

- 이미지 처리를 위한 별도의 서버를 사용했는지...??? (e.g.`NCP Object-Storage`)
    - cors 문제 발생...
    - AWS S3 느낌... 
    - NCP 필터링 `당했다`...


- 리액트 상태관리는 어떻게 처리했는지...???
    - hook API
    - useReducer, useState, etc(?) 
        - Reducer = State의 확장판...CRUD가 다되어야 유의미
        - 적어도 두 개 이상의 상태관리 시
    - switch() -> INIT, UPDATE, ADD, DELETE


- OAuth, User 테이블 구조
    - 전제조건: User가 있어야 Issue 생성

- 디비에서 이슈 목록을 가져오실 때, 성능 개선을 위해 테이블 조인이나 구성을 어떻게 진행하셨는지??
    - 한방에 Query     
    - 시나리오를 잘 짰으면 좋았을 텐데...

