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

## CustomView를 이용한 텍스트 그리기
<details> 
<summary> drawText</summary>

# CustomView drawText

CustomView에서 Text와 관련된 사고들을 적어볼려고 한다.

우선 Canvas에서 drawText를 제공한다.

오버로딩된 함수가 많지만 보편적으로 사용되는 함수는 아래와 같다.

```jsx
public void drawText (String text, 
                float x, 
                float y, 
                Paint paint)
```

text를 (x,y)에 paint를 이용해서 그리는 것이다.

내가 그리고자하는 text와 좌표값만 지정해주고 함수를 호출하기만 하면 text가 그려질거라고 생각했다..

항상 그려지는 text의 좌표가 이상함을 느꼈다.

![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/bc1dc8e8-1e91-4cc4-a71c-8f7c21f8e339)

분명히 사각형의 중점을 넣어줬는데 위에 그려지는것처럼 보였고, 실제로 위로 그려졌다.

중점에 텍스트를 그리기 위해서는 그저 좌표를 중점으로 주면 안된다는것을 느꼈다.

![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/da2fb915-e89a-4952-962b-ecb9eaccb263)

y를 기준으로 위로 그려지는 느낌이다.

하지만 나는 y가 내가 텍스트가 그려질 중앙으로 되길 원했고, 값을 더해줘서 그려질 y의 값을 바꿔주었다.

![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/21710d14-3f1c-4e36-8f11-c1be12ff1743)

확실히 정렬된 느낌이다.
내가 지정한 세로줄의 간격값인 lineHeight를 내가 그리고자하는 y값에 더해줬다.

내가 맡았던 작업은 그린 text의 width와 height에 맞게 마인드맵의 노드들의 크기를 조절해주는 작업이었다.

따라서 그려진 텍스트의 width와 height를 구해야 했고, 그 과정은 많이 복잡했고 어려움을 겪었다.

내가 그릴 text의 width를 구하는 코드는 아래와 같다.

![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/a4e5a524-0959-4535-ab74-31c5b52b188e)

```kotlin
textPaint().measureText(text)
```

![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/881ad91e-33b5-4e3a-ac4c-e90c5574dcae)

실제로 텍스트의 내용과 로그를 찍어보고 width가 정상적으로 측정된것을 확인했다.

하지만 이 작업에서도 찝찝했던점은 text의 size를 지정해줘도, font와 글자모양에 따라 측정되는 width가 달라서

정확한 width인지 측정하기가 정말 어려웠다.

다음 작업은 height를 구해야한다.

height를 구하는 방법은 두가지가 있다.

![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/6b0fb134-deb2-41f1-8c77-90ca3e65755d)

위 방식은 첫번째 방식으로  drawText의 좌표계라고 이해하면 편할것이다.

![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/09279ef1-1a49-409a-b7e1-1b3e07cc9005)
---
### canvas drawText width, height 길이 측정

- 노드의 크기를 입력한 텍스트에 따라 자동으로 width와 height를 결정해주는 과정에서 height가 굉장히 문제가 많았다.
    
![image](https://github.com/boostcampwm2023/and07-MindSync/assets/99114456/7673e247-0a11-4498-931f-20e6628e6286)    
- 위와 같이 가로로 길게 쓴 텍스트에 대해서는 간단하게 텍스트가 그려지는 width의 길이를 구할 수 있었다.
- 하지만 세로로 길게 늘려 쓴 1\n2\n3\n4\n text와 같은 경우는 문자열을 줄바꿈 단위로 split하고 폰트의 크기를 곱해줬다.
- 하지만 그 과정에서 의도와 다르게 노드의 높이가 텍스트를 완전히 담지 못했다.
- 이유를 찾아보니 폰트가 같아도 글자마다 너비와 높이가 달랐고, 각 줄마다 너비와 높이를 계산해서 높이를 적용하니 해결됐다.

</details>

## CI 구축
[MindSync CI](https://jja2han.tistory.com/408)

## CD 구축
[MindSync CD](https://jja2han.tistory.com/409)

## Navigation Component를 사용하고 느낀점
[Navigation Component](https://jja2han.tistory.com/410)