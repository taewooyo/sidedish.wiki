# 1.1. Rules

## 1.1.1. Git Flow

1. 특정 작업에 대한 이슈를 생성한다.
2. Feature branch를 생성한다. => ex) feature/add-api
3. Add - Commit - Push - Pull Request - Merge의 과정을 거친다.

# 1.2. Branch

Branch는 가능한 한 작업단위, 기능단위로 생성한다. 
단, 같은 범위의 기능이라면 같은 브랜치를 사용한다. 예를 들면, 회원가입 기능 구현 시 아이디 중복 체크, 비밀번호 확인, 아이디 유효성 확인 등은 회원가입 하나로 구분한다.

## 1.2.1. Branch Naming Rule

- `main` : 개발이 완료된 산출물이 저장될 공간
- `develop` : feature 브랜치에서 구현된 기능들이 merge될 브랜치
- `feature` : 기능을 개발하는 브랜치, 이슈별/작업별로 브랜치를 생성하여 기능을 개발한다
- `fix` : 버그를 수정하는 브랜치

`feature/기능설명` `fix/기능설명`


# 1.3. Issue  

- 작업 시작 전 Issue 생성이 선행되어야 한다.

- 이슈 생성 시 Github 오른편의 Assignee, Label, Project, Linked Pull Requests 를 적용한다. 
- Assignee는 해당 이슈의 담당자, Label에는 담당자를 추가한다. 이슈 관련 작업이 끝나면 Issue를 Close한다.

# 1.4. Commit

## 1.4.1. Commit Rule

`<Prefix>: <Description>`

- fix : 버그, 오류 해결
- feat : 새로운 기능 구현
- docs : README나 WIKI 등의 문서 개정
- refactor : 내부 로직은 변경 하지 않고 기존의 코드를 개선하는 리팩토링 시
- chore : 그 이외의 잡일/ 버전 코드 수정, 패키지 구조 변경, 파일 이동, 가독성이나 변수명, reformat 등
- ui : 레이아웃 코드만 추가되거나 수정되었을 시
- test : 테스트 코드 추가

## 1.4.2. Commit Example

```
feat: room DB 기반 작업 추가
docs: 리드미 파일에 개발자 추가
```

# 1.5. Pull Request

Pull Request는 아래 양식으로 요청을 보낸다.

```
## Issue

- close #ISSUE_NUMBER

## Description

- [x] 할 일 완료
```