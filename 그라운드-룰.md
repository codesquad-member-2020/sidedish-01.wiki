# 데일리 스크럼

1. 데일리 스크럼 시간 : 
    - 일 1회(11:00)
    - 온라인으로 11시에 행아웃으로 스크럼을 진행한다.
    - 각 클래스 별 현재 진행 상황과 오늘 할 일을 주로 이야기한다.
    - 팀장은 데일리 스크럼을 정리해서 이슈에 올린다.
        - 팀원들은 데일리 스크럼 이슈에 각자 회고를 올린다.

# 커밋 컨벤션 가이드

### [**Header] Commit Type**

| 타입 | 설명 |
|--|--|
|Feat|새로운 기능 추가
|Fix|버그 수정
|Docs|문서 수정
|Refactor|코드 리팩토링
|Style|코드 포맷팅 (코드 변경이 없는 경우)
|Test|테스트 코드 작성
|Chore|소스 코드를 건들지 않는 작업(빌드 업무 수정)

### [**Header] [ClassName] Subject**

변경된 내용 요약

### [**Body]**

자유로운 커밋 메서지 작성

### [**Footer]**

- associate with #이슈번호
```
    [Class Name] Commit Type : Subject
    
    Body
    
    Footer
```
```
    [FE] feat : index page 구현
    
    - 자유롭게 작성
    - index.java : returnIndex()
        - return 값으로 /resource/index.html 전달
    
    associate with #1
```
# 브랜치 관리규칙

1. master 브랜치는 완성된 기능만 있어야 한다.
2. dev 브랜치는 완성된 기능만 추가해야 한다.
3. 작업은 develop 브랜치에서 브랜치를 생성하여 진행한다.
    - FORM : feature/class/myfeature
    - 예시) feature/be/login, feature/fe/logout, feature/iOS/logout
4. feature 브랜치로 push 하면서 작업을 진행한다. 
    - feature 브랜치에서 기능 구현이 마무리되면 develop 브랜치에 PR을 보낸다.
    - dev PR merge는 팀장에게 요청하고 팀장이 merge 한다.

# issue 컨벤션
- issue 생성 시 만들어진 템플릿을 이용한다.
- Labels은 1개 이상 추가하며 적절한 라벨을 붙인다. 
    - 예 : 기능 구현 시 enhancement를 추가한다.  

# 배포
- develop 브랜치에 deploy 브랜치를 만들어서 배포를 진행한다.

# 팀장 제도
- 4팀은 팀장을 1명 둠으로써 팀장은 다음과 같은 일을 진행한다.
