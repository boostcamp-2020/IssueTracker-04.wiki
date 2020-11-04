작업내역
---

### IOS

- 공통
    - 작업 분할을 위한 SlideView 레이아웃 임시 설정
    - 작업 분할을 위한 SlideView Drag Event 처리 임시 구현

- 이슈 상세뷰
    - 이슈 정보 데이터를 보여주는 영역을 CollectionView ReusableView로 구현하여, 헤더로 추가
    - 댓글 데이터를 보여주는 영역을 CollectionView Cell로 구현하여 추가
    - String을 통하여 생성될 Label의 크기를 예측하는 함수를 구현하여 DynamicHeight 적용

![](https://i.imgur.com/UG8Z7Fs.png)

- 이슈 상세뷰 슬라이드뷰
    - 이슈 상세 뷰 및 레이아웃 추가
    - labels 콜렉션 뷰 에서 동적으로 width를 계산하는 방법이 쉽지 않음.. 내일 다시 생각해보기로..

![https://i.imgur.com/jUb4bKm.png](https://i.imgur.com/jUb4bKm.png)