## 간단한 함수 사용하기 

```javascript
<script setup>

import { ref } from 'vue'

const name = 'Dongs Coder3'

const greeting = (name) => {
  return 'Hello, ' + name
}
const greet = greeting(name) // function 재정의

</script>

<template>
  <div class="name"> {{ greet }} </div>
</template>
```

> 출력 `Hello, Dongs Coder3`

## 버튼 생성, 클릭 시 내용 바꾸기

```javascript
<script setup>
import { ref } from 'vue'

const name = ref('Dongs Coder')

const updateName = () =>{
  name.value = 'leedonghyuk' //ref 사용 시 value 포함
  console.log(name)
}
</script>

<template>
  <div class="name"> {{ name }} </div>
  <button class="btn btn-primary" //부트스트랩 사용
  v-on:click="updateName">Click</button>
</template>
```
