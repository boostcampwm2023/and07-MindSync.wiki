## Android

### 뷰 ID 네이밍

- 기본 형식 : 뷰_레이아웃이름_기능설명
    - `textview` : `tv`
    - `button`: `btn`
    - `recyclerview` :  `rv`
    - `view` : `view`
    - `guideline` : `gl_레이아웃이름_방향`
    - `imageview` : `iv`
    - `checkbox` : `cb`
    - `radiobutton` : `rb`
    - `edittext` : `et`
    - `textfield` : `tf`
    - `textfiledlayout` : `tfl`
    - `divider` : `divider`
    - `cardview` : `cv`
    - `imagebutton` : `imgbtn`
    - `chipgroup` : `cg`
    - `chip` : `chip`
    - `switch` : `switch`
    - `toolbar` : `tb`
    - 

### 레이아웃 prefix

- `view_<what>` : 커스텀 뷰 레이아웃
    - view_mind_map.xml → `android:id="@+id/mmv_hello"`
- `item_<what>` : 리사이클러 뷰 아이템 레이아웃
    - item_food.xml

### Resource

Color

- 프로젝트 기본 색상은 색상이름 + 1234 (피그마에서 이름 설정)
    - 번호가 작을수록 진한색
- 

Drawable

- btn_ : 버튼으로 쓰이는 이미지
- ic_ : 아이콘, 벡터에 사용하는 이미지
- img_ : 실제 사진
- div_ : divider로 활용되는 이미지

Strings  

- `장소_설명`
- 화면 별로 String.xml을 생성
    - strings-home.xml → string name: home_next
        - home_next_description
- 전체에서 사용되면 `strings-all.xml`

Dimen

```markdown
<resources>
    <dimen name="text_medium_regular">18sp</dimen>
    <dimen name="text_large_regular">32sp</dimen>
    <dimen name="text_small_regular">14sp</dimen>
    <dimen name="text_caption_regular">12sp</dimen>
</resources>
```

Style

- 사용시에 추가예정

## Kotlin

### 참고

(https://kotlinlang.org/docs/coding-conventions.html)

- Boolean을 부정할 때는 ! 대신 not()을 사용한다.
- `it`, `this` 대신 명시적인 이름쓰기

### 클래스 명

- 단어의 첫글자만 Upper case

```jsx
class User
class Food
```

### 변수명

- 데이터 타입을 포함하지 않기 붙이지 않기
    - ex ) foodList → foods

### if

- else if 보다는 when을 사용하자!!  중괄호도 무조건 적기

```kotlin
if (a==0) {

} else {

}
```

### when

```kotlin
when {
		main -> {

		}
		
		soup -> {

		}

} 
//2줄 이상은 중괄호로 감싸기, 1줄은 중괄호 사용하지 않기.
when {
		main -> main()
		soup -> soup()
}
```

### 함수

- 첫 단어를 제외한 다음 단어부터 첫글자 upper case
- 동사로 시작
- 테스트 함수 이름 : 테스트대상_action/input_기대결과
    - ex) `fun fetchState_noComplete_returnException()`

```kotlin

fun get(): Int {
	return 0
}

fun set() {

}

// Remote에서 데이터를 가져올 때 사용
fun fetch() {

}

// Local에서 데이터를 가져올 때 사용
fun load() {

}
```

### 화면 전환

- Dialog: show

```kotlin
fun showDeleteDialog()
```

- Fragment: navigate

```kotlin
fun navigateToDetail()
```

### 클래스 내부 함수 순서

```kotlin
class Example {
	// 띄우기 (프로퍼티가 있어도 띄우기)
	private val _binding : 
	private val binding get() = _binding
	private val viewModel by viewModels()

	init{
	
	}
	
	override onCreate(){

	}
	// 추가적인 생명주기 함수
	fun A()	{
	
	}
	override onDestory(){

	}
	

}

```

- 프로퍼티
- 생성자
- init
- onCreate
- onCreateView
- 추가 생명주기 함수(onResume, …)
- 함수
- onDestroy