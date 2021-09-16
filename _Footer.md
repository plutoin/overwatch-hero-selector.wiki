### 반복되는 URL 보간 사용 가능

```scss
$url: "https://raw.githubusercontent.com/ParkYoungWoong/overwatch-hero-selector-vanilla/master/images";

background-image: url("#{$url}/bg.jpg");
```

### `.hero:hover` 클래스 중첩시키기

```scss
.hero {
      width: 88px;
      height: 84px;
      margin: 4px;
      border: 3px solid #ffffff;
      border-radius: 10px;
      box-sizing: border-box; /* border가 들어간 만큼 요소 크기 커지는 것 방지 */
      background-color: #555;
      overflow: hidden;
      transform: skewX(-14deg);
      transition: 
        transform .1s, 
        background-color .6s;
      &:hover {
        background-color: #ff9c00;
        transform: skewX(-14deg) scale(1.3);
        z-index: 1;
      }
    }
```

### 이미지 주소와 이미지 클래스 반복

```scss
@for $i from 1 through 32 {
	// .hero
  &:nth-child(#{$i}) .image{
  background-image: url("#{$url}/hero#{$i}.png");
  }
}
```