
![image](https://github.com/ldh0308-hello-vue/ldh0308-hello-vue.github.io/assets/142721325/cc957321-0afa-4b58-9303-defbb0f9d182)

- 해당 코드
```javascript
<script setup>
import { ref, onMounted } from 'vue'

// reactive state
const count = ref(1)

// functions that mutate state and trigger updates
function increment(){
  //count.value = count.value + 1
    count.value++
}

// lifecycle hooks
onMounted(() => {
  console.log(`The initial count is ${count.value}.`)
})
</script>

<template>
  <button @click="increment">Count is: {{ count }}</button>
</template>

<style scoped>
button {
  font-weight: bold;
}
</style>
```

- `ref()`
Composition API에서 반응 상태를 선언하는 권장 방법은 다음 `ref()` 함수를 사용하는 것입니다.

```javascript
import { ref } from 'vue' //vue
const count = ref(0) //초기 값
```

- `ref()` 인수를 가져와서 속성이 있는 ref 객체 내에 래핑되어 봔환합니다. `.value`.
```javascript
const count = ref(1)
// functions that mutate state and trigger updates
function increment(){
  count.value = count.value + 1
  //count.value++ 도 가능
}

// lifecycle hooks
onMounted(() => {
  console.log(`The initial count is ${count.value}.`)
})
```

### 텍스트 보간
- 데이터 바인딩의 가장 기본적인 형태는 "Mustache" 구문을 이용
```javascript
Count is: {{ count }}
```

### v-if (CountUp Ex)
```javascript
<script setup>
import { ref } from 'vue'

const counter = ref(0)
</script>
<template>
        {{ counter }}
        <p v-if="counter < 5">5보다 작습니다.</p>
        <p v-else>5와 같거나 큽니다.</p>
        <button @click="counter++">클릭하면 숫자 업</button>
</template>
```
### v-for (json 가져오기)
```javascript
<script setup>
import { ref } from 'vue'
import science from "./assets/science.json"

const snews = ref(science.articles)
</script>
<template>
        <li v-for="snews in science.articles">
          {{ snews.title }}
        </li>
</template>
```

### computed
- **데이터가 바뀔 때 화면에 그려지는 무언가가 바뀔 때 사용**
- template 안쪽으로 들어가는 문법
```javascript
<script setup>
import { reactive, computed, ref } from 'vue'

const author = ref ({
name: 'John Doe',
books:[1,2,3]
})
</script>

<template>
  <p> Has published books:</p>
  <span>{{ author.books.length > 2 ? 'Yes' : 'No' }}</span>
</template>          
```

- computed 설정하여 사용하는 문법
```javascript
<script setup>
import { reactive, computed, ref } from 'vue'

const author = ref ({
name: 'John Doe',
books:[1,2,3]
})
// a computed ref
const publishedBooksMessage = computed( () => {return author.value.books.length > 2 ? 'Yes' : 'No' })
</script>

<template>
  <p> Has published books:</p>
  <span>{{ publishedBooksMessage }}</span>
</template>
```

-ing
![image](https://github.com/ldh0308-hello-vue/ldh0308-hello-vue.github.io/assets/142721325/2476de93-4cc2-4027-b46e-b89babe6409e)

```javascript
<script setup>
function say(message){
    alert(message)
}
</script>

<template>
 <button @click="say('hello')">Say hello</button>
 <button @click="say('bye')">Say bye</button>
</template>
```
### v-model
![image](https://github.com/ldh0308-hello-vue/ldh0308-hello-vue.github.io/assets/142721325/d08c3027-2b8a-40d9-9d81-63980d34f2b4)

```javascript
<script setup>
import { ref } from 'vue'

const message = ref('')
</script>

<template>
  <span>Multiline message is : </span>
  <p style="white-space: pre-line;">{{ message }}</p>
  <textarea v-model="message" placeholder="add multiple lines"></textarea>
</template>
```

### Lifecycle Hooks

```javascript
<script setup>
import { ref, onUpdated, onMounted, onBeforeUpdate } from 'vue'
const count = ref(0)
onMounted( () => {
        console.log('Mounted', document.getElementById('count').textContent)
        })
onBeforeUpdate( () => {
        console.log('BeforeUpdate', document.getElementById('count').textContent)
        })
onUpdated(() => {
  console.log('Updated', document.getElementById('count').textContent)
})

</script>

<template>
 <button id="count" @click="count++">{{ count }}</button>
</template>
```

이벤트는 @로 많이 
### input
```javascript
   <script setup>
   import { ref } from 'vue'
   let id = 0
   const newTodo = ref('')
   const todos = ref([
           { id : id++, issue: 'BackLog'},{id : id++, issue: 'Todo'},
           { id : id++, issue: 'Going Hawaii'}
 ])

  function addTodo(e){
  //    e.preventDefault();  // 이벤트 막기
      todos.value.push({id : id++,issue : newTodo.value})
  }

  function removeTodo(todo){
      console.log('dddd')
      todos.value = todos.value.filter(item => item !== todo)
  }
  </script>
  <template>
      <form @submit.prevent="addTodo">  <!-- 위에 e.preventDefault() 대신에  submit.prevnet 를 달아도 됨. -->
          <input v-model="newTodo">
          <button>할 일 추가</button>
      </form>
      <ul>
          <li v-for="todo in todos">
              {{ todo.issue }} - <button @click="removeTodo(todo)">Done</button>
          </li>
      </ul>
 </template>
```

### 실습#1
```javascript
<script setup>
import { ref } from 'vue'

const show = ref(true)
const list = ref([1, 2, 3])
</script>

<template>
 <button @click="show = !show">List 렌더링 ON/OFF </button>
 <button @click="list.push(list.length + 1)">List 추가</button>
 <button @click="list.pop()">List 제거</button>
 <button @click="list.reverse()">List 뒤집기</button>

<ul v-if="show">
 <li v-for="item of list">{{item}}</li>
</ul>
<p v-else-if="list.length">List is not empty, but hidden.</p>
<p v-else>List is empty.</p>
</template>
```

### 실습#2
```javascript
<script setup>
import { ref, watch } from 'vue'

const todoId = ref(1)
const todoData = ref(null)

async function fetchData() {
    todoData.value = null
        const res = await fetch(
                `https://jsonplaceholder.typicode.com/todos/${todoId.value}`
                )
        todoData.value = await res.json()
}
fetchData()
</script>

<template>
    <p>Todo id: {{ todoId }}</p>
    <button @click="todoId++" :disabled="!todoData">Fetch next todo</button>
    <p v-if="!todoData">Loading...</p>
    <pre v-else>{{ todoData }}</pre>
</template>
```

### Watch
- 일반적인 방법 
```javascript 
async function fetchData() {
    todoData.value = null
        const res = await fetch(
                `https://jsonplaceholder.typicode.com/todos/${todoId.value}`
                )
        todoData.value = await res.json()
}
fetchData()

/*function get() {
    fetchData()
    todoId++
}*/

</script>

<template>
    <p>Todo id: {{ todoId }}</p>
    <button @click="todoId++&&fetchData()" :disabled="!todoData">Fetch next todo</button>
    <p v-if="!todoData">Loading...</p>
    <pre v-else>{{ todoData }}</pre>
</template>
```

- watch 사용
```javascript
async function fetchData() {
    todoData.value = null
        const res = await fetch(
                `https://jsonplaceholder.typicode.com/todos/${todoId.value}`
                )
        todoData.value = await res.json()
}
fetchData()

/*function get() {
    fetchData()
    todoId++
}*/

</script>

<template>
    <p>Todo id: {{ todoId }}</p>
    <button @click="todoId++&&fetchData()" :disabled="!todoData">Fetch next todo</button>
    <p v-if="!todoData">Loading...</p>
    <pre v-else>{{ todoData }}</pre>
</template>
```

`https://jsonplaceholder.typicode.com/`
Json 데이터 활용하기 사이트

## json-server 검색기능 구현
```javascript
<template>
    <input v-model="searchQuery" placeholder="검색어를 입력하세요" @input="search">
    <ul>
      <li v-for="post in filteredPosts" :key="post.id">Id: {{ post.id }} - Title: {{ post.title }} - Views: {{ post.views }}</li>
    </ul>
</template>


<script setup>
import { ref, onMounted, watch } from 'vue';
// import axios from 'axios';

const searchQuery = ref(''); //양방향 검색 담을 그릇
const posts = ref([]); // json 값 담을 그릇
const filteredPosts = ref([]); // 출력 값 담을 그릇

async function fetchData() {
    posts.value = null
        const res = await fetch(
                `https://palworld-json-server.fly.dev/posts`
                )
        posts.value = await res.json()
}

// const fetchData = async () => {
//   const response = await axios.get(`https://palworld-json-server.fly.dev/posts`);
//   posts.value = response.data;
// };

const filterPosts = () => {
  if (searchQuery.value) {
    filteredPosts.value = posts.value.filter(post => post.title.includes(searchQuery.value));
  } else {
    filteredPosts.value = posts.value;
  }
};

onMounted(() => {
  fetchData();
});

watch(searchQuery, filterPosts);
</script>

<style>
#app {
  text-align: center;
  margin-top: 20px;
}

ul {
  list-style-type: none;
  padding: 0;
}
</style>
```
