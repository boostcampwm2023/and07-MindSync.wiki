## 2023-11-27
<details>
<summary>이번 주 해야할 일</summary>
<div markdown="1">

- AOS
    - CRDT 코드 kotlin으로 바꾸기
    - UI 미리 만들기
    - 로그인
        - 문서 받으면 로그인 기능부터 작업하기
    - 웹소켓 통신
        - 로그인 없이 가능하니 이것부터하고
        - message를 “명령 객체(node 객체)” 식으로 보내고,
        - 서버쪽에서 보내주는 것도 “명령 객체(node 객체)” 식으로 받으면 됨
        - 받으면 CRDT 작업하는 것까지.
- BE
    - 필요한 API 만들기
    - CRDT 연결
    - 사람들이 중간에 나가고, 재접속 했을 때의 처리
    - 순환 막는 방법
        - 서로 서로 노드쪽으로 이동하는 명령이 들어왔을 때

</div>
</details>

<details>
<summary>AOS 스프린트</summary>
<div markdown="1">

- CRDT 코드 kotlin으로 바꾸기 ⇒ 사람 3명 + GPT
    - 빠르게 GPT를 이용하자
- 웹소켓 통신 ⇒ 3명 + 서버분이랑 같이
    - 로그인 없이 가능하니 이것부터하고
    - message를 “명령 객체(node 객체)” 식으로 보내고,
        - delete / remove
    - 서버쪽에서 보내주는 것도 “명령 객체(node 객체)” 식으로 받으면 됨
    - 받으면 CRDT 작업하는 것까지.
- UI 미리 만들기
- 로그인

</div>
</details>

<details>
<summary>BE 스프린트</summary>
<div markdown="1">

- 회원
    - 회원 인증
        - JWT 토큰
        - access token 확인
        - refresh token이 올 때 access token 발급
        - RTR 방식 좋을지? 일단 추가적인 이슈로
    - 캐시서버 api랑 BE 연결
    - 소셜 로그인
        - kakao OAuth app 만들기 (우선)
        - naver 혹은 google OAuth app 만들기
        - access 토큰 발급 까지는 모듈화 가능할 듯?
        - oauth redirection api
    - 회원가입 안 함
- 마인드맵
    - 방에 새로 들어왔을 때 처리 이벤트 만들기
        - 기존 유저가 새로 들어왔을 때
        - 새로운 유저가 들어왔을 때
    - 작업 들어왔을 때 처리 이벤트 만들기
        - 일단은 서로 주기
- 캐시서버
    - 스페이스 들어가기, 나가기 구현
    - 유저가 들어간 스페이스 목록 보여주기
    - 스페이스에 접속한 프로필 보여주기
    - 보드 몽고DB 저장
    - 보드 출력 api
</div>
</details>

## 2023-11-28

<details>
<summary>어제 한 일</summary>
<div markdown="1">

- AOS
    - CRDT 코틀린으로 바꾸기
- BE
    - 유저가 방에 들어갈 때, 나갈 때 처
    - 들어간 방 목록
    - 방에 들어온 유저 목록
    - .env파일에서 환경변수 가져오기

</div>
</details>

<details>
<summary>오늘 할 일</summary>
<div markdown="1">

- AOS
    - CRDT 고칠 거 고치기
- BE
    - 로그인 관련 API 구현하기
    - 시간 남으면 API 만들기

</div>
</details>

## 2023-11-29

<details>
<summary>어제 한 일</summary>
<div markdown="1">

- AOS
    - [socket.io](http://socket.io/) 통신
- BE
    - MongoDB랑 연결하기
        - MySQL Workbench랑 UI가 다름
    - 로그인
        - JWT Access Token 발급
        - 인증
        - 더미 데이터로 실행함

</div>
</details>

<details>
<summary>오늘 할 일</summary>
<div markdown="1">

- AOS
    - [socket.io](http://socket.io/) 통신에 CRDT 적용해보기
- BE
    - MongoDB 데이터 가져오는 방식 변경
    - 캐시서버 배포
    - passport 적용
    - OAuth 적용

</div>
</details>

## 2023-11-29

<details>
<summary>어제 한 일</summary>
<div markdown="1">

- AOS
    - [socket.io](http://socket.io/) 실시간 통신 성공
    - 노드 이동
        - 이동 후 정렬이 안 되었음
- BE
    - 로그인 인증
        - 아직 구현 전부 안 됨
    - 캐시 서버 swagger 적용

</div>
</details>

<details>
<summary>오늘 할 일</summary>
<div markdown="1">

- AOS
    - 노드 이동 후 정렬 해결하기
    - 자동 배포 해결??
- BE
    - 로그인 어제 하던 거 계속하기
    - refresh token redis 써서 저장
    - 캐시 서버 배포, 자동 배포도??
- 멘토링 할 거 티타임 시간에 모여서 적기

</div>
</details>
