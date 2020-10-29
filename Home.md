# 🔥 TEAM 4


## 🛎 Repository

---

[boostcamp-2020/IssueTracker-04](https://github.com/boostcamp-2020/IssueTracker-04)

## 🏆 Member

---

장준영 J176 JunYoung7 

[JunYoung7 - Overview](https://github.com/JunYoung7)

장규영 J174 jangky000

[jangky000 - Overview](https://github.com/jangky000)

윤병휘 S037 ByoungHwi

[ByoungHwi - Overview](https://github.com/ByoungHwi)

오동건 S033 DonggeonOh

[DonggeonOh - Overview](https://github.com/DonggeonOh)

박제구 J085 Zigje9

[Zigje9 - Overview](https://github.com/Zigje9)

## 📗 오늘 계획

---

[10.27 계획](https://www.notion.so/10-27-4c7bda934ed0446786bc077dd0774d06)

[10.28 계획](https://www.notion.so/10-28-48ea046bea4845a8a148824ddc0a0be3)

[10.29 계획](https://www.notion.so/10-29-ac3915a6740840f59b96aafd32462534)

## 📙 스크럼 회의록

---

[10/27 DAY 2](https://www.notion.so/10-27-DAY-2-f86d846018e64a2599a48e3847be5fba)

[10/28 DAY 3](https://www.notion.so/10-28-DAY-3-bd32e41b708d4c8d83b17d6c63401c5e)

[10/29 DAY 4](https://www.notion.so/10-29-DAY-4-2060605ec5064b8f9ef1e330e28b3fa5)

## 🏅 프로젝트

---

**`작업내역`매일 매일 작성하기**

[WEB 요구사항 분석](https://www.notion.so/WEB-cdab6e56c4c64fd1a51822f4fd6d446a)

[WEB 작업 내역](https://www.notion.so/WEB-37d95e6f902646a7839f41c4e182e0b4)

## 🤝 API

---

[API](https://www.notion.so/API-22a562e8e5994fa79a1b8ca8624e3abd)

[이슈 트래커 백로그 0.0.0](https://docs.google.com/spreadsheets/d/1ICBlr6AFnKSkzpVQsYajE0_k_dBgLBnohmngdtfsJtw/edit#gid=1288962717)

## ✍️ 그룹 회고

---

[1](https://www.notion.so/1-446c1f575c294910983384f2b1f84c03)

## 🌴 브랜치 전략

---

git-flow 기반의 브랜치 전략 채택

- 0 lv: master
    - 통합을 위한 최상위 브랜치
- 1 lv: Client, Server, IOS
    - 각 브랜치가 git-flow 전략의 master 처럼 동작
    - develop branch에 feature branch를 통합하며 개발 진행
    - release branch를 두어 배포 버젼을 관리하며 개발 진행
- 2 lv: 뷰 페이지 별 branch
- 3 lv: 뷰 하위 feature branch

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/abedac5d-8b8c-4f34-81ad-989e889939fb/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/abedac5d-8b8c-4f34-81ad-989e889939fb/Untitled.png)

## 🚥 Ground Rule

---

- 코드리뷰 방법
    - 주 1회 코드리뷰 in 줌 - 수요일 13시
    - 깃헙을 통한 상시 리뷰 (PR 보낼때 리뷰어 선정)

- 코딩 컨벤션
    - IOS

         기본적으로 [Swift style guide](https://github.com/github/swift-style-guide) 를 채택하여 코드를 작성한다.

         Style guide를 무의식적으로 지키지 않을 경우를 대비하여 [Swift lint](https://github.com/realm/SwiftLint) 라는 도구를 사용하여 코딩 컨벤션을 지키도록 한다. Swift lint를 사용하면 코딩 컨벤션을 타이트하게 지킬 수 있다.

    - WEB
        - ESLint
        - Prettier

- CI 도구 선택 및 운영
    - Travis CI 를 깃헙과 연동하여 사용

    [Travis CI - Test and Deploy Your Code with Confidence](https://travis-ci.org/)

- 이슈관리
    - 주 마다 마일스톤으로 이슈 관리

- 짝 프로그래밍
    - 주 1회 이상 모든 인원이 참여한다.
    - LiveShare? VSCode?

- 팀 규칙
    - 19시까지 PR 보내기를 권장한다.
        - PR 요청 시 최소 한명의 팀원이 확인한다. (선 리뷰 후 머지)
    - Commit 메시지 양식
        - 메세지는 한글로 작성한다.
        - 커밋의 타입은 소문자로 작성한다.
        - 제목의 끝은 명사형으로 작성한다. (구현, 추가, 삭제, 수정 등...)
        - 제목 끝은 마침표(.)를 금지한다.
        - 본문은 "어떻게" 보다 "무엇을", "왜" 를 설명한다.
        - ex) 커밋 메세지 예시

            ```csharp
            feat : OAuth api 구현

            <Why>를 위한 <What>
            로그인을 위한 OAuth api 구현
            객체 의존성 역전을 위한 프로토콜 추상화
            ```

        - 커밋 템플릿 메세지

            ```xml
            # 타입v:v제목

            ##### 제목은 최대 50 글자까지만 입력 ############## -> |

            # 본문은 위에 작성
            ######## 본문은 한 줄에 최대 72 글자까지만 입력 ########################### -> |

            # <타입> 리스트
            #   feat    : 기능 (새로운 기능)
            #   fix     : 버그 (버그 수정)
            #   refactor: 리팩토링
            #   style   : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
            #   docs    : 문서 (문서 추가, 수정, 삭제)
            #   test    : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
            #   chore   : 기타 변경사항 (빌드 스크립트 수정 등)
            # --------------------------------------------------------------
            # 메세지는 한글로 작성
            # 타입 첫 문자는 소문자로 작성
            # 제목의 끝은 명사형으로 작성
            # 제목 끝에 마침표(.) 금지
            # 본문은 "어떻게" 보다 "무엇을", "왜"를 설명
            ```

        - commit template 참고사항

            [좋은 커밋 메시지를 작성하기 위한 커밋 템플릿 만들어보기](https://junwoo45.github.io/2020-02-06-commit_template/)

    - PR 메시지 양식
        - 예시: [https://github.com/boostcamp-2020/swift-w2-pokergame/pull/64](https://github.com/boostcamp-2020/swift-w2-pokergame/pull/64)
        - 예시2: [https://github.com/boostcamp-2020/swift-w2-pokergame/pull/91](https://github.com/boostcamp-2020/swift-w2-pokergame/pull/91)
    - ☕️ 티 타임 및 회의 (18:30)
        - 공통적으로 회의 할 내용이나 티 타임을 한다.

## 🗂 Backlog

---

이슈 트래커 백로그 `수정시 버전업데이트 해주세요`

[이슈 트래커 백로그 0.0.0](https://docs.google.com/spreadsheets/d/1ICBlr6AFnKSkzpVQsYajE0_k_dBgLBnohmngdtfsJtw/edit#gid=0)

## 📁 공유 노트

---

[1](https://www.notion.so/1-a4a148490514462da0a70b66386360b6)

## 🔑 데이터 베이스

---

### ERD

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fa466eb9-60ec-4124-829d-23b904a0612a/_2020-10-28__10.34.22.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fa466eb9-60ec-4124-829d-23b904a0612a/_2020-10-28__10.34.22.png)