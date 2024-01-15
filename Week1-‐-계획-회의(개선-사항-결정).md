<details>
<summary>1월 14일 회의</summary>

## 안건

1. 카톡방 새로 만들기
2. 각자 하는일 Github Project 그대로 이용해서 나타내기
3. 코어타임
    1. 재한님 : 평일 6시 이후에만 가능함
    2. 상준님 : 화요일 8시 X
    3. 찬희님 : 다음주, 다다음주는 평일 X (오후 9시 이후)
    
    ⇒ 정기회의시간을 정하자
    
    - 정기회의 시간 **토요일 8시**

## 앞으로 할 일

### 추가하고 싶은 기능

1. 현재 선택된 노드 다른 유저들에게 보여주기
2. 네트워크 끊김 처리
3. 서버 연결이 안될때 이동되는 대기 페이지 만들기
    1. ex. 현재 연결이 불안정합니다. 재시도 중입니다. 같은..
        1. (지금 에러를 그대로 보여주는 토스트 메세지 대신에)
4. google play store 배포 CI/CD
5. 마인드맵 그림 내보내기 (pdf, jpg, png 등)
6. 마인드맵 썸네일을 실제 마인드맵 그림으로
7. 마인드맵 화면 중앙으로 이동되는 버튼
8. 마인드맵 각 노드 클릭시 그 노드가 화면 중심에 오게 포커스 이동
9. node1->node2->node3 에서, node3을 node2에 드래그하면 node1->node3->node2 로 이동되도록?
10. AWS로 서버 이동하기
    1. github actions 추가
11. 백엔드 보안 부분 보충하기
    1. [[socket.io](http://socket.io/)](http://socket.io)
    2. API
12. 무중단 배포 해보기
13. 보드에 처음 들어갈때 마인드맵에 맞게 전체적으로 보여주기
14. 이동할 때 부모 노드 기준으로 트리형식으로 옮기기 

### 리팩토링

1. MIndMapContainer 리팩토링
    1. MindMap 컨테이너 ViewModel로 옮길 수 있는지 확인
    2. 안되면 MindMapContainer 빌더 패턴으로 개선
2. MindMapContainer 빌더 패턴으로 개선
3. Zoomlayout 개선
4. Flow(uiState,uiEvent) 개선
5. 뷰 렌더링 코루틴 이용해서 최적화해보기
6. Jetpack Compose
    1. 설정하기
    2. 프로필 UI Compose 마이그레이션
7. Loading 처리

### 이번주 해야 할 작업

- 찬희님
    - AWS로 서버 이동하기
        - github actions 추가
- 재한님
    - Flow(uiState,uiEvent) 개선
- 상준님
    - Jetpack Compose 마이그레이션
        1. 설정하기
        2. 프로필 UI Compose
    - google play store 배포 CI/CD
    - Loading 처리
- 선아님
    - MIndMapContainer 리팩토링
        - MindMap 컨테이너 ViewModel로 옮길 수 있는지 확인
        - 안되면 MindMapContainer 빌더 패턴으로 개선

## 결정사항

- 정기회의 시간 **토요일 8시**
</details>