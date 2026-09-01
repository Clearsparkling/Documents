# Vitest

## Getting Start

[Vue Test Utils Getting Start](https://test-utils.vuejs.org/zh/guide/essentials/a-crash-course.html)

[Testing Library](https://testing-library.com/docs/)

### Arrange Act Assert(布置 执行 断言)

我们通常将测试代码分为三个部分，布置 执行 断言

```typescript
import { test, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import TodoApp from './TodoApp.vue'

// 以下使用Vue Test Utils
test('creates a todo', async () => {
  const wrapper = mount(TodoApp)

  await wrapper.get('[data-test="new-todo"]').setValue('New todo')
  await wrapper.get('[data-test="form"]').trigger('submit')

  expect(wrapper.findAll('[data-test="todo"]')).toHaveLength(2)
})
```

布置：为测试设置场景

执行：模拟用户如何与组件与应用程序交互

断言：对组件的当前状态进行断言

> [!NOTE]
>
> 在测试中更新DOM是一个异步操作，因此务必使用`async`和`await`

### globals

在每个测试中我们都需要导入很多的包来使用，但每个测试导入的大部分包都是相同的，使得我们编写一个测试变得更加繁琐，我们可以通过全局注册Vitest中的一些核心API来减少导入

`vite.config.ts`

```typescript
import { defineConfig } from 'vite'

export default defineConfig({
  test: {
    globals: true,
    setupFiles:['./tests/setup.ts'] // 可以将重复导入的包都导入在setup.ts中
  }
})

```

`tsconfig.json`

```json
{
	"compilerOptions": {
    "types": ["vitest/globals"],
  }
}
```

>[!NOTE]
>
>在开启globals全局注册之后，会将afterEach()一并注册，咋afterEach中会自动调用clearTestingData()来清除所有环境，以保证每次测试的环境都不会被干扰，所以我们在每个测试都需要使用的组件可以在beforeEach中挂载。

```typescript
import Vitest from '@/components/Vitest.vue'

afterEach(() => {
  const wrapper = mount(Vitest)
})
```

