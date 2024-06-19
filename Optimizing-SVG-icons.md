# Optimizing SVG icons

- [SVGOMG](https://svgomg.net/)에서 `svg` 소스코드를 복사 붙여넣기 후 `MARKUP` 탭을 클릭

- 자주 사용하는 최적화 옵션

  * Prettify markup
  * Style to attributes
  * Round/rewrite number lists
  * Sort attrs
  * Prefer viewBox to width/height

- 속성 중 `stroke`, `fill`은 `currentColor`로 적용(css로 스타일 잡아줌)

- `<svg />` 속성 중 `fill="none"`은 `<path />`, `<g />`로 옮겨 줌. 단 `fill` 속성에 색상이 지정이 되어있을 경우 해당 과정 생략.

- **[예시]** 어도비 xd에서 svg로 추출 후 SVGOMG를 적용한 결과

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 23 20">
  <defs>
    <clipPath id="a">
      <path fill="currentColor" d="M0 0h23v20H0z" transform="translate(-1 -2)"/>
    </clipPath>
  </defs>
  <g fill="currentColor" clip-path="url(#a)" transform="translate(1 2)">
    <path d="M5.674 6.241a.993.993 0 0 1 1.315 0L9.605 8.63v-8a.933.933 0 0 1 1.859 0v8l2.616-2.389a.993.993 0 0 1 1.315 0 .8.8 0 0 1 0 1.2l-4.2 3.838-.009.008-.013.012-.037.03-.009.007-.047.033-.013.008-.044.026h-.008l-.053.027-.012.006-.053.022-.028.01-.016.005-.027.008-.022.007h-.009a1.01 1.01 0 0 1-.259.034 1.01 1.01 0 0 1-.251-.032h-.032l-.027-.009h-.012l-.031-.011-.054-.023-.012-.005-.054-.027h-.008l-.044-.027-.013-.008-.047-.033-.009-.007-.037-.03-.013-.011-.009-.008-4.2-3.838a.8.8 0 0 1 0-1.2"/>
    <path d="M20.406 13.592a2.579 2.579 0 0 1-2.589 2.563H3.228a2.579 2.579 0 0 1-2.589-2.563v-2.913a.858.858 0 0 1 1.715 0v2.913a.871.871 0 0 0 .874.865h14.59a.871.871 0 0 0 .874-.865v-2.913a.858.858 0 0 1 1.715 0Z"/>
  </g>
</svg>
```