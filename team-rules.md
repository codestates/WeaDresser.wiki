# Team Rules

## PR 형식
commit message 와 동일하게

## Commit message
[commit message type] : simple commit message

commit message type
* feat : 새로운 기능에 대한 커밋
* fix : 버그 수정에 대한 커밋
* build : 빌드 관련 파일 수정에 대한 커밋
* chore : 그 외 자잘한 수정에 대한 커밋
* ci : CI관련 설정 수정에 대한 커밋
* docs : 문서 수정에 대한 커밋
* style : 코드 스타일 혹은 포맷 등에 관한 커밋
* refactor : 코드 리팩토링에 대한 커밋
* test : 테스트 코드 수정에 대한 커밋
* add : 기능도 아니고 문서도 아니고 애매한 뭔가를 추가할 때
* delete : 삭제
* update : 버전 업데이트
* move : 코드나 파일 이동
* modify : 수정
* correct : 문법 오류, 타입 변경, 오타 등

( ex: 1. fix : [fix] 네비게이션 바(nav bar)) 한글로 하돼 한글로 설명이 어려운 경우 옆에 수정하는 컴포넌트나 페이지의 이름과 기능을 넣음

참고 : 1. https://beomseok95.tistory.com/328<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. https://hyeran-story.tistory.com/99

## Communication Rule
 - 에러 해결한 것들은 디스코드에 공지해주기

 - 본인 담당이 아닌, 다른 컴포넌트를 수정해야 할때, 해당 컴포넌트 담당자와 소통하기(예시: app.js 와 같은 상위 컴포넌트) 중요!!!!
 
 - 삼진 아웃 제도 (팀원끼리 합의한 규칙을 어긴경우가 세 번 이상이 되면 admin 권한 박탈)

## Issue 형식
* KPT 회고
* Client task
* Server task
* 일정 특이사항
* error 사항(디스코드 소통창과, issue 에도 loging)

## Branch 이름 형식
master

dev

feature-기능 구현할 이름

branch 이름 / 컴포넌트 이름

( ex: feature-login )

## 변수 & 함수 이름
*Camel-case

( ex: 1. clientLogin
        2. serverSignUp )
*함수 이름: 동사형
## className Naming Case
- kebab-case (케밥 케이스) - _하이픈으로 단어를 연결하는 표기법_

(ex: `<div className="sign-up>, <div className="container-box">`)

## Directory & File 이름
Pascal-case
( ex: 1. ClientSide

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. ServerSignOut)
## Node & npm 버전 통일
- Node v16.13.0
- NPM v8.10.0

## lint-
JS semistandrard