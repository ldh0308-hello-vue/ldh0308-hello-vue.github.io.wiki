- Github Page로 배포하기 위한 작업
build 부분에 outDir: "docs"를 추가하는 것은 Vite 프로젝트를 빌드할 때 생성된 정적 파일들을 docs 디렉토리에 저장하도록 하는 것입니다. 이는 GitHub Pages에서 정적 파일을 호스팅하기 위한 관행 중 하나

```javascript

  import { fileURLToPath, URL } from 'node:url'
 
  import { defineConfig } from 'vite'
  import vue from '@vitejs/plugin-vue'
 
  // https://vitejs.dev/config/
  export default defineConfig({
    plugins: [
      vue(),
    ],
    resolve: {
      alias: {
        '@': fileURLToPath(new URL('./src', import.meta.url))
      }
    },
    build:{
      outDir: "docs"
      },
  })
```