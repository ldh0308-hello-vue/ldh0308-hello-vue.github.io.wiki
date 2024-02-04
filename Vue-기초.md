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

<style>
  .name {
    color: rgba(232, 232, 238, 0.91);
  }
</style>
```

> 출력 `Hello, Dongs Coder3`