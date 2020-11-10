# 스크럼

## IOS

### 네트워크 서비스 구현
- NetworkService 에서 URLRequest를 만들어서 각각의 NetworkManager에서 활용 가능하도록 구현

### CollectionView 와 Pangesture를 어떻게 자연스럽게 섞어서 사용할 수 있을지에 대한 고민
- gesture에 의한 좌표 계산시 collectionView의 contentsOffset 을 포함시키는 방식으로 수정 예정

### 라벨 및 마일스톤 추가 화면 및 CRUD 기능 구현
- 형식이 정해진 입력에 대한 처리 (색상 HexColor / 마일스톤 완료날짜)
- 정해진 화면 외부 영역에만 대한 터치이벤트 처리


### 슬라이드뷰의 close button 동작 기능 구현
 - close button을 누르면 slide view가 내려가도록 구현
 - 이슈 상세 뷰에서 이슈 open, close 라벨을 바꾸도록 구현

## 목표 
**완성**

## WEB

### 이슈목록

- 전체 issue list 반환을 위한 api 최종 구현 완료
- 정확한 반환데이터 형식을 위한 반환 데이터 가공
- 반환 데이터 가공을 위해 각 요소별로 함수화
- 문자열 그대로 전송하기 위해 author_name.user_name으로 구체적으로 접근하여 전송

### 이슈생성/이슈상세
**이슈 상세 레이아웃**
- commentBox 컴포넌트
- issueControl 컴포넌트
- submitComment 컴포넌트

**Dropdown 메뉴**
- select item function 구현
- check item funciotn 구현

### 레이블목록/마일스톤목록
**라벨 목록 페이지 레이아웃 작업**
- feat : label View 레이아웃 추가
    - greenBtn 컴포넌트 분리
    - header 컴포넌트 분리
    - labelList 컴포넌트 분리
    - labelRow 컴포넌트 분리
    - whiteBtn 컴포넌트 분리
    - labelView 레이아웃 완성

**마일스톤 목록 페이지 레이아웃 작업**
- feat : milestone view 레이아웃
    - milestones 라우터 추가
    - milestone 레이아웃 완성
    - milestoneList 추가
    - milestoneRow 추가





