### 查看Vite当前的生产环境

``` javascript
import.mate.env.MODE 
// development / production

import.mate.env.DEV
// true / false

import.mate.env.PROD
// true / false
```

### alias

`tsconfig.app.json`

```typescript
"paths": {
      "@/*": ["./src/*"]
    },
```

`vite.config.ts`

```typescript
// 直接读取tsconfig.json中的path配置生成路径别名，避免同一个配置书写两遍导致两次配置不一致
tsconfigPaths: true,
// 替代
alias: {
  '@': fileURLToPath(new URL('.src', import.meta.url)),
},
```



## Plugins

### vite-aliases

自动生成别名：检测当前目录下包括src在内的所有文件夹，并帮助我们去生成别名
