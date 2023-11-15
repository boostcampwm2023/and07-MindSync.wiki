# API 버전 선택
<details>
<summary>minSdk를 26으로 선택한 이유</summary>
1. 2023년 11월 기준, 한국에서 26 버전(오레오 8.0) 미만의 사용자는 1프로가 되지 않는다.<br>
    <img width="300" alt="스크린샷 2023-11-15 오후 12 14 37" src="https://github.com/boostcampwm2023/and07-MindSync/assets/75965560/575aa2ee-0451-4646-ab8e-3665675f45b4">  <br>
    - [출처](https://gs.statcounter.com/android-version-market-share/mobile/south-korea/#monthly-202311-202311-bar)<br>
2. 음성통화 기능을 지원하게 되면 PIP 모드를 사용할 수 있을 것 같다.  <br>
    - PIP 모드는 API 26버전부터 지원  <br>
        - [출처-안드로이드 공식문서](https://developer.android.com/about/versions/oreo/android-8.0?hl=ko#opip)  <br>
3. API 26 버전 이상을 사용한다면, TextView 크기에 따라 텍스트가 자동 조절 되는 기능을 이용할 수 있다  <br>
    - 마인드맵 크기에 따라 텍스트 크기가 조절되도록 하는 기능도 같이 개발할 수 있다.
        - [출처-안드로이드 공식문서](https://developer.android.com/about/versions/oreo/android-8.0?hl=ko#atv)
</details>
 
# 모듈화

<details>
<summary>모듈화을 해야할까?</summary>  

사실 팀원 모두 모듈화를 해야하는 이유에 대해서 명확하게 얘기하지 못했다.  
따라서 필요에 의해서 추후에 모듈화를 하기로 결정했다.
마인드맵 / 캔버스 / 워크 스페이스 등 화면
- view / network 
    - data (와이파이 없을때 상황.. 추후 지원)
    - 추후 마인드맵 / 캔버스 분리
- network 모듈로 분리했을 때 장점이 뭘까?
- 모듈화의 장점 결론이 안나옴
   멘토님한테 물어보기
   추가 조사 해보고 고민해보기. 
</details>

# 아키텍처 선정 이유
<details> 
<summary>왜 MVVM을 선택했을까?</summary> 
<br>

**아키텍처 결정 방식** : 각자 MVP, MVC, MVI, MVVM에 대해 조사해보고 비교해서 아키텍처 패턴을 결정하자

# 결론
- MVC
   - MVC 패턴을 사용하게 된다면 Activity가 View를 표시하는 역할과 Controller의 역할을 같이 하기 때문에 결국 코드를 잘 짜려고 하다보면 계층 분리를 더 하게 될 것 같다. 그래서 결국 MVVM과 유사한 형태로 작업하게 될 것 같다.

- MVP
   - Model과 View의 의존성은 분리했지만 View와 Presenter의 의존성이 생겨난 구조이다. MVVM과 비교를 해보면 Presenter와 ViewModel의 역할이 비슷하지만,
MVVM 은 ViewModel을 재사용 가능하고, View와의 의존성이 낮다. MVVM이 MVP의 상위호환이지만, MVVM의 진입장벽이 높은것도 사실이다. 팀원들 모두 MVVM 패턴에 익숙해졌기 때문에 MVP를 선택할 이유는 없다고 생각한다.

- MVI
   - 학습에 많은 시간이 필요할 것 같다. 구현해야할 기능이 많으니 우선 익숙한 MVVM으로 구현하는 게 더 나을 것 같다.

# 조사내용
## 이재한 - MVP
### 설계 패턴이 중요한 이유
- 설계 패턴이 중요한 이유는 장기적으로 강력하고, 테스트 및 유지 보수가 쉬운 앱을 만들기 위해서
`즉 유지 보수의 비용을 최대한 적게 사용하기 위해서이다`.

### MVP의 설계 구조
우선 MVP는 Model, View, Presenter로 구성되어 있다.  
![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/9b25b1cb-f0e6-47f6-a672-5ca592770b9e)

MVP는 View(UI)와 Model을 분리시켰다는점이 이전의 설계 패턴과의 차이점이다.
두 계층을 분리시켰기때문에, 자연스럽게 UI와 Model의 결합도가 낮아졌고, 각각을 테스트하기 용이하다.  

### MVP의 흐름
![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/89e4b107-1ac9-4d1e-b319-b8d3a7feb3bb)

### MVP와 MVVM의 차이
- MVP는 View와 Modele을 분리시켰지만, Presenter가 View와 Model의 강하게 의존하고 있다.
- MVVM의 ViewModel은 View를 모른다. 즉 의존성이 낮다.
- Presenter와 View의 관계는 반드시 1:1 관계를 유지해야한다.
- ViewModel과 View의 관계는 1:1, 1:N 모두 가능하다.
- 즉 Presenter는 `재사용할 수 없지만` ViewModel은 `재사용 할 수 있다`.

### 정리
이러한 점을 보면 MVP는 MVVM보다 과연 좋은 설계 패턴인가에 대해서 많은 의문성을 불러일으킨다.
절대적으로 MVVM이 MVP패턴보다 좋다고 말을 할 수는 없지만 통상적인 프로젝트에서는 MVVM이 MVP보다 지속적으로 
서비스를 관리하는데 용이하기 때문에 좋은 패턴이고, 그렇기에 많이 선호되는 디자인 패턴이라고 생각한다.

## 양선아 - MVC
### MVC의 구성요소
![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/f2556afa-4b96-48f0-b8db-8c1ca2ecf448)
- Model, View, Controller
- Model : 데이터, UI 상태, 비즈니스 로직 ex) User class
- View : 입력이 들어왔을 때 동작을 알지 못하는 단순 UI를 나타내는 역할 ex) activity_my_page.xml.
- Controller : 사용자의 이벤트에 따라 모델 객체 or 뷰를 변화시킴 ex) MyPageActivity, MyPageFragment

### MVC의 장단점
장점
- 단순해서 이해하기 쉬움

단점 
- 안드로이드 특성 상 Controller는 Activity
   ⇒ Activity가 View를 표시하는 역할과 Controller 역할을 같이 수행해야함. 즉 Controller인데 View와 강한 종속성을 가짐.
   ⇒ 기능추가를 하든, 테스트를 할 때는 Activity에 코드가 있게 되면 안드로이드에 종속되기 때문에 용이한 테스트 / 기능 분리를 위해서는 결국 또 주요 기능은 클래스 등으로 분리해야 쓰기 편해짐
   ⇒ **어차피 역할 분리를 해야함 → 결국 다른 패턴**
- **View와 Model 사이의 의존성**
   Model에 UIState도 포함되기 때문에 View가 Model과 의존성을 가지고 있음.
      - 예를 들어 사용자가 좋아요를 눌렀는지 여부(isFavorite) 같은걸 Model에 저장함
      ⇒ View의 변경이 Model에 영향을 미치게 됨
      **⇒ 두개를 분리하는 중간 계층을 하나 두는게 두개를 분리하기 좋음 → 결국 다른 패턴**   

### 결론 
- MVVM 패턴을 사용해야 하는 이유 
   - MVVM 패턴은 Model, View, ViewModel로 이루어짐
      - Model : MVC의 Model과 같음
      - View : Activity, xml
      - ViewModel: 뷰를 만드는데 필요한 로직을 가지고 있는 모델
- Activity가 Controller여서  모델 객체 변경 / 뷰 변경 두가지 역할을 가지고 있었는데, 모델 객체 변경을 ViewModel이 맡게 되면서 Activity는 뷰 변경의 역할만 하면 되게 됐음!
## 이상준 - MVI
![image](https://user-images.githubusercontent.com/39490416/282340398-fc18fb95-34da-4bcb-a373-3d79f8f098fb.png)  
- 앱의 유일한 상태와 데이터를 갖고 있는 불변 객체
View
- Model로 받은 데이터를 보여주는 화면
Intent
- 안드로이드의 Intent가 아니라 앱의 상태를 바꾸라는 요청을 의미
- 따라서 모델은 Intent를 통해서만 업데이트가 가능하다
### MVI 패턴이 왜 나오게 되었을까??
- MVVM 패턴에서 해결되지 않는 문제점이 있었고 이를 해결하기 위해 나오게 됨
- 그럼 어떤 문제가 있을까?
    - 상태 문제 : 화면을 나타내는 정보, 프로그래스바 상태, 버튼 활성화 등 상태들이 있는데 이것이 무수하게 많아지면 관리하게 힘들고 의도치 않은 방향으로 제어될 수 있음 → 서버로부터 데이터를 받은 것을 다 보여줬음에도 불구하고 프로그래스바가 계속 보이는 현상이 발생할 수 있음
    - 부수 효과 : 서버를 호출하거나 데이터베이스 접근에서 우리는 어떤 결과를 얻을 수 예상할 수 없음 따라서 이에 맞는 상태를 대응하는데 어려움이 있음
    - Compose를 도입하기 전에는 ViewModel 객체에 상태를 선언하면서 관리했지만 Compose 도입 된 이 후 View에 접근해서 업데이트 할 필요성이 없어짐 따라서 상태 관리에 대해 집중하다 보니 MVI가 더 효율적일 수 있음
### 장점
- 상태 문제 해결
- 부수 효과 문제 해결
- 단방향 데이터 흐름
    - 사용자 액션이 새로운 Intent로 변경, 해당 Intent로 부터 새로운 Model을 만들어 View를 갱신함 이것이 반복적으로 한 방향으로 흐르게 됨
    - 따라서 Intent로 부터 모델을 생성할 때 만 새로운 모델 객체가 생성이 된다. 이러한 구조로 인해 예측 가능한 상태를 설정할 수 있다
### 단점
- 작은 변경에도 Intent를 통해 해야함
- 모델을 업데이트 하기 전에 매번 새로운 인스턴스를 생성해야 함 → 많은 객체가 생성하게 되면 가비지컬랙션이 빈번하게 발생 될 가능성이 있음
</details>