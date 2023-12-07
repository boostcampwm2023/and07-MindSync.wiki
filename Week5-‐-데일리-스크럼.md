## 2023-12-04
- 스프린트 계획 회의!
- [API 명세서 주소](http://223.130.162.235:3000/api-docs#/)
<details>
<summary>백엔드 스프린트 회의</summary>

### BE
- 찬희
    - 마인드맵 개선
        - 보드 mongoose 연결
        - 보드컬렉션에는 uuid, 스페이스 uuid, 데이터
        - tree + crdt 데이터를 json 형태로 직렬화, 역직렬화
        - tree + crdt 데이터를 보드마다 저장
        - 방에 들어오면 json 데이터를 보내서 현재 마인드맵 상태 보내기
        - 누가 어떤 노드를 선택하고 있는지
    - 보드 관련 api
        - mongo db로 만들 듯
        - 보드 목록 불러오기
        - 보드 만들기 post
            - 스페이스 id
            - 빈 데이터
        - 슈뢰딩거의 고양이 전법으로 deletedAt, createdAt
            - deletedAt 등록 안된 애들은 보드 목록에 보여주고
            - 등록 된 애들은 휴지통 목록에서 보여주되 7일이 지난건 빼고 보여주고, db에서 진짜 삭제
    - socket.io에 guard 추가
        - 이 스페이스에 조인된 애인지 판단?
        - message의 데이터에 access token을 보내게?
- 용환
    - 프로필 - 1
        - 얘가 맞는지 확인하는 로직 필요
        - 서버에서 할일은 이 프로필을 요청하는 유저가 동일 유저인지 확인
        - 메인 페이지에서 프로필 get 요청
        - 프로필 없으면 생성 페이지로 이동 해서 post 요청
    - refresh token - 2 access token 시간을 늘리던가 하면 될 듯
        - mysql로 저장하면 캐싱 기능을 사용해서 좋음
        - refresh token에 들어갈 문자열과 refresh token의 만료시간 attribute를 가지고 있어야 함
        - 키벨류가 key-email : value-유저정보
        - 리프레시 검증하는 서비스 하나 만들어서 거기서 토큰을 key 벨류를 유저정보
        리프레시 토큰 발급을 할때 캐시에다가 풋 하고, 발급할때마다 회원정보 update
        그리고 리프레시 토큰 컬럼 index 생성
        - refresh 토큰 블랙리스트 테이블
    - 스페이스 관련 api - 1
        - 초대코드
            - 스페이스 uuid, 초대 코드, createdAt으로 테이블 만들어서
            시간이 지났으면 그땐 delete 안됐으면 스페이스에 조인 등록
    - 프로필 사진 관련 object storage - 1
    - 임시 db 개선 - 3
        - 파일 생성 함수 개선 - 얘는 우선순위 0
        - any 삭제 좀
</details>

<details>
<summary>안드로이드 스프린트 회의 </summary>

### AOS
- 공통
   - Hilt 적용하기
- 이상준
    - 프로필
- 양선아
    - 로그인
        - 12/4 월까지 끝내볼 예정
    - Repository 구조 적용하기
        - LoginRepository
- 이재한
    - 보드
       - 추가 API 구현 및 적용
       - 삭제 API 구현 및 적용
       - 보드 목록 불러오기 API 구현 및 적용
    -스페이스
       - 추가 API 구현 및 적용
       - 삭제 API 구현 및 적용
       - 편집 API 구현 및 적용
       - 스페이스 목록 불러오기 API 구현 및 적용
- 멀티 프로필은 후 순위.
- 레포지토리 패턴 구현 → Hilt 적용
- 유저 관련 작업을 우선순위로
    - 보드와 스페이스 관련 API들이 유저가 필요하기 때문
- 열려 있는 API는 User의 post와 get, 나머지는 access Token이 있어야 사용가능
- 이미지 형식으로 서버에 전송하기 (프로필 or 이미지) -> 모두 다 이미지 형태로 서버에 전송

</details>

## 2023-12-05

<details>
<summary>Be</summary>

- BE
    - 마인드맵 데이터 직렬화, 역직렬화
    - 방 들어오면 클라이언트로 트리 데이터 보내주기
- 만료기한 무제한인 액세스 토큰 있으면 좋겠다

</details>

<details>

<summary>AOS</summary>

- AOS
    - 스페이스 생성,삭제,편집,초대 API 적용
    - 프로필 생성,삭제,편집 API 적용
    - 로그인 과정에서 Access Token, Refresh Token 받아서 저장하기
    - 모든 헤더에 Access Token 달아서 보내지도록 하기
    - 401 응답이 오면 Refresh Token 으로 Access Token 재요청하도록 하기

</details>

<details>
<summary>공통회의</summary>

- 마인드맵 관련 API에서 반환타입은 CrdtTree vs CrdtTree의 Tree
    - 백엔드에서 CrdtTree의 Tree가 아닌 다른 Json 형식으로 보내서 클라이언트에서 바꿔주면 좋을것 같다.
![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/421d2432-aeef-43b2-b12c-c913559ee2a9)


</details>

## 2023-12-06
<details>
<summary>어제 한 일</summary>

- BE
    - 리프레시 토큰 생성
    - crdt 트리 직렬화, 역직렬화, 리팩토링
- AOS
    - Refresh Token / Access Token 저장
    - 로그인, 토큰 재요청을 제외한 모은 요청 헤더에 Bearer $accessToken 넣어줌
    - 401 에러를 받았을 때 처리
        - message에 refresh token이 만료되었다고 적혀있거나 / refersh token이 null 이라면 ⇒ 로그인 페이지로 이동
        - 그게 아니면 refresh token을 다시 받아오는 요청
    - 요청을 보낼 때 / 받을때 헤더를 로그에 찍어주는 logger 추가 (잘들어가는지 확인용)        
![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/366ecf22-1e0c-4df7-a9f3-a660f8650967)
        
    - 프로필 이미지, 닉네임 저장
    - 프로필 이미지 불러오기
        
   ![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/6a39d8e9-0163-4075-b445-6d88c717dcc5)
        
    - 스페이스를 생성하면 서버에 추가하고 서버로부터 uuid를 받아서 스페이스 생성
   
    ![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/98974411-0de1-4e05-9d97-4ca1d9bbd8a9)
    
    ![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/9e399413-7a68-421d-bb37-053104164074)
    
    - 스페이스를 검색하면 서버에 있는 스페이스를 받아와서 정보를 추출

</details>

<details>
<summary>오늘 할 일</summary>

- AOS
    - 스페이스 관련 API를 profile_uuid를 담아서 보내도록 수정
    - 스페이스 관련 API 모두 완료가 목표(삭제,수정)
    - 그 뒤에 보드 API 관련 작업
    - 프로필 관련 API 모두 완료
- BE
    - 마인드맵 [[socket.io](http://socket.io/)](http://socket.io) 이벤트 만들기
    - 마인드맵 데이터 저장하기

</details>

<details>
<summary>공통 회의</summary>

- GetSpace → 404일때 decoding이 되지 않는 문제가 발생
    - Status Code랑 Body에 스페이스 객체를 보내는 방향으로 수정
- 멀티 프로필 vs 단일 프로필
    - 단일프로필로 가는걸로.
- 로그인할때 profile_uuid를 받게끔 요청

</details>

## 2023-12-07

<details>
<summary>어제 한 일</summary>

### BE
- Mindmap 사용자 입장 시 tree 데이터 반환
- Operation 들어오면 서버 tree에 적용
- 로그아웃 상태 코드 보내기 [204]
- 스페이스 초대 코드 만료 6시간, 초대 코드 만료 후 들어갈 경우 만료라고 메시지 전달
- 프로필 → 멀티 프로필 (모든 코드에 적용)
- 프로필 사용하는 API 전체적으로 수정
- 스페이스 참가, 나가기 구현, 목록 확인은 테스트를 해봐야 함.

### AOS
- 백엔드에서 받은 CrdtTree 직렬화할 CrdtTree Class 생성
- ImagePicker 및 저장공간 권한 클래스 분리
- 스페이스 초대 코드 발급 및 스페이스 정보 추출 API 적용
- 프로필 수정 및 정보 추출 API 적용
- Space 패키지 분리
- 초대 코드 복사 기능
- Token 얻어오기 response data class 수정
- 로그아웃 이벤트 테스트 → 안돼서

</details>
<details>
<summary>오늘 할 일</summary>

### BE

- 보드 관련 API 수정
- API 개선
- 시간 지난 데이터들 비우기 및 개선

### AOS

- 스페이스 참가, 나가기 API 적용
- 보드 추가 삭제 목록 API 적용
- 마인드맵 init Tree 구현
</details>

## 2023-12-08