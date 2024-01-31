- `ref()`
Composition API에서 반응 상태를 선언하는 권장 방법은 다음 `ref()` 함수를 사용하는 것입니다.

```javascript
import { ref } from 'vue' // vue
const count = fef(0) // 초기 값
```

- `ref()` 인수를 가져와서 속성이 있는 ref 객체 내에 래핑되어 봔환합니다. `.value`.

### 텍스트 보간
- 데이터 바인딩의 가장 기본적인 형태는 "Mustache" 구문을 이용
```javascript
Count is: {{ count }}
```