## Custom View 부수기
<details> 
<summary> Custom View</summary>

**추후 수정**
```
마인드맵과 컨버스를 다루는 프로젝트인 만큼 커스텀 뷰를 구현해서 이용해야 하고
커스텀 뷰를 구현하기 위해선 View에 대한 이해가 필요하다
```
### View
> 사용자 인터페이스 구성 요소의 기본 요소를 나타내며, 그리기 및 이벤트 처리를 담당한다.
### View의 생명주기

1. construtor()

2. onAttachedToWindow()

3. onMeasure()

4. onLayout()

5. dispatchToDraw()

6. onDraw()

### invalidate vs requestLayout

 
</details>

## 터치 이벤트를 알아보자
<details> 
<summary> onTouchEvent()</summary>
</details>

## CI 구축
<details>
<summary> MindSync의 CI 구축</summary>

```text
Github action을 사용해서 CI/CD를 구축하기 전에 나는 CI/CD 라는 개념을 들어본적이 없어서 정리하고자 합니다.
```

### CI(Continous Integration)

<aside>
💡 지속적인 통합
</aside>


CI를 제대로 구축하면 코드의 새로운 변경사항을 레포지토리에 적용할때마다 빌드 및 테스트를 거쳐서 merge가 된다.
저희팀과 같은 경우는 코틀린 컨벤션을 검사하는 ktlint를 CI로 구축을 해서 특정 브랜치에 push나 PR을 날릴 경우 Github action으로 등록한 workflow에 따라서 자동으로 검사를 합니다.
<img width="705" alt="image" src="https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/b7e974b4-39ec-41f4-a130-4cd2c1b132d8">

<img width="708" alt="image" src="https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/e855cf5b-7a21-4712-9425-68b3bac73203">

PR을 보내면 Github action에서 자동으로 검사해서 포함된 코드가 컨벤션을 지켰는지, 지키지 않았는지 검사를 합니다.
그라운드룰로 코틀린 컨벤션을 꼭 지키면서 작업하자!라서 필요한 작업이었습니다.

더 많은 CI 적용이 있지만 현재까지는 ktlint만 구축했습니다.
더 다양한 CI를 적용해서 자동화 시키고 싶네요.. ㅎ

CI 구축을 위한 Github action은 yaml이라는 코드의 형식으로 구현할 수 있습니다.

```jsx
name: AOS-ktlint
on:
  pull_request:
    branches:
      - main
      - AOS-develop
  push:
    paths:
      - '**.kt'
jobs:
  ktlint:
    name: AOS-ktlint
    runs-on: ubuntu-latest
    steps:
      - name: checkout mindsync
        uses: actions/checkout@master
        with:
          fetch-depth: 1
      - name: ktlint
        uses: ScaCap/action-ktlint@master
        with:
          github_token: ${{ secrets.github_token }}
          reporter: github-pr-check
```

### on

동작과 브랜치를 지정해서 적절한 이벤트가 발생하면 자동으로 실행이 됩니다.

저희팀같은 경우는  main과 AOS-develop라는 브랜치에 PR을 보내거나,

kt 파일을 푸쉬할 경우 실행하도록 했습니다.

### jobs

실행할 구체적인 동작을 의미합니다.

### runs-on

어떤 OS에서 실행될 것인지에 대한 명시이고, 저희는 ubuntu의 최신버전을 이용했습니다.

### steps
작업이 실행될 순서인데  
저희는 [reviewDog/ktlint](https://github.com/ScaCap/action-ktlint%EC%97%90%EC%84%9C) 에서 구현한 ktlint action을 사용했습니다.
추가적으로 적용하고 싶은 CI로는
- 빌드 전에  clean 
- gradle 빌드 자동화
   - 매번 gradle을 빌드하는게 오래걸려서 자동화 해주고 싶네요.
<details>
