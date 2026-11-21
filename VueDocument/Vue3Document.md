# Vue3 Document

## 响应式

### `ref()`

Vue文档中推荐在CompositionApi使用ref()来定义响应式状态

```vue
<script setup>
	import { ref } from 'vue'

	const count = ref(0)
  
  // 使用.value来获取
  console.log(count.value)
</script>
<template>

	// 在模板中使用可以省略.value,vue会自动解构
	<div>
    {{ count }}
  </div>
</template>
```

#### 为`ref()`标注类型 TS

```vue
<script setup>
	import { ref, type Ref } from 'vue'
  
  const count = ref: Ref<number | null>(0)
</script>
```

#### DOM更新时机

当你修改了响应式状态，对应的DOM会被自动更新，但DOM更新并不是同步的，Vue会在nextTick更新周期中缓冲所有状态的修改，然后只更新一次。

需要等待DOM更新完后再执行的额外代码，可以使用`nextTick()`

```vue
<script>
	import { nextTick } from 'vue'
  
  async function increment (){
    count.value++ 
    await nextTick()
    // 此时的DOM已经更新
  }
</script>
```

### `reactive()`

另一种声明响应式状态的方式，使用`reactive()`使对象本身具有响应性

使用reactive常用来代理对象、数组等集合类型，它并不能代理如string、number这样的原始类型

```vue
<script setup>
  import { reactive } form 'vue'
  
	const state = reactive({
    count: 0
  })
  
  console.log(state.count)
  
  // reactive()是返回一个原始对象的代理，它与原始对象是不相等的
  const raw = {}
  const proxy = reactive(raw)
  console.log(raw === proxy) // false
  
</script>
```

#### 从reactive中结构且不丢失响应式

我们用es6的解构语法对reactive代理的对象进行解构，里面的值会丢失响应式，但如何在不丢失响应式的同时解构对象呢？

```vue
<script setup>
import { reactive, toRef, toRefs }	from 'vue'
  
const state = reactive({
  count: 1,
  num: 2
})

const { count } = state // 丢失响应式

const countRef = toRef(state, 'count') // 此时更改countRef时，state.count会同时变化，反之毅然

// 多个数据同时解构可使用toRefs
const { count, num } = toRefs(state)

</script>
```

## 组件传参

### Props

#### 使用V-Bind将参数绑定到子组件

``` vue
//Father.vue

<script>
    import { ref,reactive } from 'vue'
    import Son from './Son.vue'
    
    
    const title = reactive({
        name:"父亲",
        password:"123456"
    })
    
    const value = ref()
</script>

<template>
	
	//动态绑定：
	//在绑定一个对象时，必须使用v-bind绑定
	<Son v-bind="title">
   </Son>

	//在绑定一个参数时候，可以直接使用 ":" 绑定
	<Son :value="value">
   </Son>

	//静态绑定：
	<Son value="This is a Prop">
   </Son>

</template>
```

``` vue
Son.vue


<script>
    
    
    // 使用defineProps解构传递的Props
    // 使用此方法解构Props不会丢失响应式
	const props = defineProps({
        name:String,
        password:String
    })
    
    
    // 使用此方法解构Props在Vue3.5版本之前会丢失响应式
    // 在Vue3.5版本之后，使用此方法解构Props不会丢失响应式
    const {name,password} = defineProps({
        name: String,
        password: String
    })
    
    // 以上两种方法在使用Vue + TypeScript的时候都不推荐使用
    // 在使用TypeScript时候 更推荐使用“基于类型的声明”
    const props = defineProps<{
        foo: string
        bar?: number
    }>
          
    // 或者将Props的类型移入单独的接口
    interface Props {
        foo: string
        bar?: number
    }
        
    const props = defineProps<Props>()
    
    // 但在使用“基于类型的声明”时，我们失去了声明默认值的能力
    // 但可以通过响应式Props解构解决
    
    // 在Vue3.5+ 版本中
    const { msg = 'hello' ,lables = ['one', 'two'] } = defineProps<Props>()
    
    // 在Vue3.4 及以下版本中
    const props = withDefaults(defineProps<Props>(),{
    	msg: 'hello',
    	lables: () => ['one', 'two']
    })
   
   
    const props = defineProps({
        name:{
            type:String,
            // 默认值
            default:"Value",
            // 是否必须
            required: true，
            // 用于验证是否合法
            validator：(value) => {
        		return value >= 0;
		     }
        }
    })
    
 

</script>
```

[Vue3.5++响应式Props解构](https://cn.vuejs.org/guide/components/props.html#reactive-props-destructure)

#### Props单向数据流

**Props/Emits在传递给组件后，都是只读的，接受数据的组件无法更改发送组件内的数据，只不过导致此问题的原因不同**

Props接收数据时，本身是双向响应式的，但Vue的响应式系统防止数据混乱，所以在Props中添加了一层readonly。

### Emits

#### 使用defineEmits()向父组件传递数据

```vue
//Father.vue
<script lang='ts' setup name='Father'>
    let sonValue = ref(0)

    const addFun = (num: number) => {
    	sonValue.value = num
	 }
	
    
    // 创建方法 在子组件发送数据更新通知后 将子组件的新数据赋值给父组件的变量
	 const decreFun = (num: number) => {
     	sonValue.value = num
	 }
     
     
     const upDateSonValue = (num: number) => {
         sonValue.value = num
     }
</script>


<template>

	<div class="sonValue">{{ sonValue }}</div>
	
	//接收到子组件的通知后 调用方法更新子组件传递过来的数据
	<Son v-bind="title" @add="addFun" @decre="decreFun" @sonValue=""/>

</template>

```

```vue
//Son.vue
<script lang='ts' setup name='Son'>
    const emits = defineEmits(['add', 'decre','sonValue'])
    
    const num = ref(0)

	 const emitAdd = () => {
    	 num.value++
    	 emits('add',num.value)
	 }

	 const emitDecre = () => {
    	 num.value--
         
         //emits向父组件发送通知
    	 emits('decre',num.value)
	 }
     
     
     //也可以直接使用watchEffect()监听需要传递给父组件的变量 然后调用emits
     watchEffect(() => {
         emits('sonValue',num.value)
     })

    
</script>

<template>

	<div class="computer">
        <button @click="emitAdd">Add</button>
        <button @click="emitDecre">Decrease</button>
    </div>

</template>

```

#### 关于Emits使用次数少，常忘逻辑，特别文档

子组件中定义

`son.vue`

```vue
<script setup>
  	const emit = definedEmits([
      'functionName'
    ])
    
    // 如搭配TS使用
    const emit = definedEmits<{
      functionName: [key:type]
    }>()
    
    const useEmitToParents = (value) => {
      emit('functionName',value)
    }
</script>
```

`parents`

```vue
<template>
		<son 
    	@functionName="parentFunction"
    ></son>
</template>
<script>
		import son from '@/components/son.vue'
  	
  	function parentFunction(value){
      console.log(value)
    }
  	
</script>

```

##### 数据走向

在son组件中调用useEmitToParents方法将参数传递给该方法 ==> 在方法内调用emit并将对应的emit选项 ==> 在parents的son模板中使用@+emit选项=父组件中定义的接收方法来接收子组件传递的数据。

#### Emits单向数据流

**Props/Emits在传递给组件后，都是只读的，接受数据的组件无法更改发送组件内的数据，只不过导致此问题的原因不同**

Emits向父组件传递数据也是单项数据流，父组件拿到后依旧是只读的，但本质上父组件拿到的并不是子组件上的变量，子组件在调用emits后向父组件发送一个通知，父组件在收到通知后调用方法，将子组件传递的值赋给父组件中声明的变量。

## 依赖注入/组件传参

### Provide

``` vue
//Ancestor
<script setup>
	import { provide } from	'vue'
	let value = ref(0)
    
    provide('name',value)
    //provide('name'==> 注入名,value ==> 值)
    
</script>
```

### Inject

``` vue
//Posterity
<script setup>
	import { inject } from 'vue'
	
	const name = inject('name')
	//const name = inject('name' ==> 注入名)
	//const name = inject('name' ==> 注入名,defualt ==> 默认值)
    
</script>
```

### Provide/Inject 双向数据流

**Provide/Inject本质上是引用的同一个ref/reactive对象，所以在调用组件内更改该值时会直接更改依赖提供者的数据**

Vue官方文档是如此解释的

[如果提供的值是一个 ref，注入进来的会是该 ref 对象，而**不会**自动解包为其内部的值。这使得注入方组件能够通过 ref 对象保持了和供给方的响应性链接。](https://cn.vuejs.org/guide/components/provide-inject.html)

### 配合响应式数据使用

如上所说，Provide/Inject双向数据流会造成**依赖提供者**和**依赖注入者**都能更改依赖提供者提供的变量的值，为防止后期维护困难、数据更改时无法溯源，我们应当尽可能保证**对任何响应式状态的更改都保持在依赖提供者的组件中**。

```vue
<script setup>
import { provide, ref } from 'vue'

const location = ref('North Pole')

function updateLocation() {
  location.value = 'South Pole'
}

provide('location', {
  location,
  updateLocation
})
</script>
```



## Axios

### Axios二次封装



``` typescript
import axios from 'axios';

const request = axios.create({
    baseURL : import.meta.env.VITE_API_URL
    // 此为在.env配置文件中创建的VITE_API_URL变量
})

export default request;
```



### Axios调用后在then中拿到的对象为Promise对象



``` typescript
request({
    method:"GET",
    url:"/front/ad/getAdList",
}).then((res) => {
    console.log(res)
    //拿到的res为Promise对象
})
// axios本身为异步函数，返回Promise对象
// 可以直接这样拿到服务器返回的值 //返回的仍为Promise对象
// 更推荐此种写法 以免在避免了Promise地狱之后 迎来then地狱
let res = await request({
    method:"GET",
    url:""
})

```



## Vite Proxy



### 在vite.config.ts中配置Proxy



```typescript
server:{
    proxy:{
        //需要代理的路径
        "/front" ：{
            //将访问这个路径的请求代理到目标地址
            //可以为字符串URL 也可以为变量
            target : loadEnv("",process.cwd()).VITE_API_URL,
            changeOrigin : true,
        }
    }
}
```



## 模版引用

### 访问模版引用

**在Vue3.5之后使用TypeScript时使用useTemplateRef可以获得自动类型推断**

``` typescript
const el = useTemplateRef<HTMLElement>('el')
```

**在Vue3.5之前需要一个显式指定的泛型和一个初始值null来创建**

``` typescript
// Vue3.5之前变量名需与模版里的ref同名
const el = ref<HTMLElement | null>(null)
```



## Composition API

### Hooks

Hooks给了开发者一种全新的具有状态的逻辑函数封装的方法，Hooks，或者称之为组合式函数，是Vue3组合式API提供的一种新的逻辑复用方案。允许开发者在函数式组件中完成生命周期，状态管理，逻辑复用能几乎全部组件的开发工作，Vue3中的Hooks结合了Vue的响应式系统，成为了一种强大的状态逻辑封装与复用机制

#### Hooks命名规范

约定俗成的将Hooks的命名为`use`开头，放置在`hooks`文件夹下

#### 如何定义一个Hooks

```javascript
import { ref } from 'vue'

export function useHooksShowcase() {
    const value = ref(0)

    function changeValue() {
        value.value += 1
    }

    return { value, changeValue }
}
```

#### 如何使用Hooks

```javascript
import { useGithubFlatList } from '@/hooks/useGithubFlatList';

const { data, loading, error, fetchFlatList } = useGithubFlatList()
```

#### Tips

在hooks中如有，需要复用的公共函数、ts类型，可以将公共函数和ts类型单独导出。

```typescript
import { ref } from 'vue'

// 将需要复用的类型导出
export type TypeScriptType = {
  content: string
}

// 将需要复用的函数导出
export function reusefn (){
  return
}

// 我们将hooks以use开头命名
export function useTemplate() {
  const result = ref(null)
  
  function chengResult() {
		result.value = 1
  }
  
  // hooks中返回的ref数据是具有响应式的
  return { result, changeResult }
}
```

