## 목차

1. [Props](#1장-props-관련)
2. [Computed](#2장-computed-관련)
3. [Ref](#3장-ref-관련)
4. [Emit](#4장-emit-관련)
5. [Mitt](#5장-mitt-관련)
6. [Mixin](#6장-mixin-관련)
7. [Composition API](#7장-composition-api-관련)
8. [Vuex](#8장-Vuex-관련)
9. [V-model 양방향 바인딩](#9장-v-model-관련)

---

## 1장. Props 관련

### Props 를 통한 child component update

* 참조 - https://hyeonyeee.tistory.com/97
* key 이용 - `key가 변하면 Vue는 예전 component 를 지우고 다시 만든다`

```
<code-highlight language="javascript" :key="componentKey">
  {{ content }}
</code-highlight>

export default {

  props: {
    title: String,
    content: { type: String, requried: true}
  },
  data() { 
    return { 
      componentKey: 0, 
    };
  },

  watch: {
    content: function(){
      this.componentKey += 1;
    }
}    
```

## 2장. Computed 관련
--

## 3장. Ref 관련

### 부모에서 자식 component 의 method 호출

```
<chart-container ref="childComponentRef"/>
...
  methods:{
    getStream : function(){
      this.$refs.childComponentRef.reload();
    }
  },
```

### 부모에서 자식 component 의 event 호출
#### Child Component
```
<template>
  <button type="button" ref="btn" @click="childFunc">Click</button>
</template>
```
#### Parent Component
```
<template>
  <child-component ref="childComponent" />
</template>
<script>
  export default{
    mounted() {
      this.$refs.childComponent.$refs.btn.click();
    }
  }
</script>
```

### 부모 컴포넌트에서 자식 컴포넌트 데이터 옵션 동기화

#### Child Component

```
<template>
  <button type="button" ref="btn" @click="childFunc">Click</button>
</template>
<script>
export default{
  data() {
    return {

    }
  }
}
</script>
```

___

## 4장. Emit 관련

### 자식에서 부모로 이벤트/데이터 전달

#### Child Component
```
data(){
  return{
    msg: '자식 컴포터넌트로부터 보내는 메세지'
  }
},
mounted(){
  this.$emit('send-message', this.msg);
}
```

#### Parent Component

```
<template>
  <child-component @send-message="sendMessage" />
</template>
<script>
import ChildComponent from './ChildComponent.vue';
export default{
  components: {ChildComponent},
  methods: {
    sendMessage(data){
      console.log(data);
    }
  }
}
```
___

## 5장. mitt 관련

### 1. 컴포넌트간 이벤트 전달

#### npm install --save mitt

#### main.js

```
import { createApp } from 'vue'
import App from './App.vue'
import mitt from 'mitt';
const emitter = mitt();
const app = createApp(App);

// emitter 로 쓰면 오류 $emiiter 로 쓰자
app.config.globalProperties.$emitter = emitter;
app.mount('#app');
```
#### Component1.vue
```
<template>
  <header>
    <button @click="toggleSidebar">toggle</button>
  </header>
</template>
<script >
export default { 
  data() {
    return {
      sidebarOpen: true
    };
  },
  methods: {
    toggleSidebar() {
      this.sidebarOpen = !this.sidebarOpen;
      this.$emitter.emit("toggle-sidebar", this.sidebarOpen);
    }
  }
};
</script>
```
#### Component2.vue
```
<template>
  <aside class="sidebar" :class="{'sidebar--toggled': !isOpen}">
      {{isOpen}}
  </aside>
</template>
<script>
export default {
  name: "sidebar",
  data() {
    return {
      isOpen: true
    };
  },
  mounted() { 
    this.$emitter.on("toggle-sidebar", isOpen => {
        console.log('toogle trigger', isOpen, this.isOpen);
        this.isOpen = isOpen;
    });
  }
};
</script>
```

### 2. 컴포넌트간 이벤트 전달 (custom class)

#### event.js (Event Class)

```javascript
//events - a super-basic Javascript (publish subscribe) pattern

class Event{
    constructor(){
        this.events = {};
    }

    $on(eventName, fn) {
        this.events[eventName] = this.events[eventName] || [];
        this.events[eventName].push(fn);
    }

    $off(eventName, fn) {
        if (this.events[eventName]) {
            for (var i = 0; i < this.events[eventName].length; i++) {
                if (this.events[eventName][i] === fn) {
                    this.events[eventName].splice(i, 1);
                    break;
                }
            };
        }
    }

    $emit(eventName, data) {
        if (this.events[eventName]) {
            this.events[eventName].forEach(function(fn) {
                fn(data);
            });
        }
    }
}

export default new Event();
```

#### main.js
```javascript
import Vue from 'vue';
import $bus from '.../event.js';
...
app.config.globalProperties.$bus = $bus;
...
```
___

## 6장. Mixin 관련

### mixin 을 통해 공통 전역 함수 사용

#### mixins.js
```javascript
import axios from 'axios';
export default{
    methods:{
        async $api(url, method, data){
            return (await axios({
                method,
                url,
                data}).catch(e=>{
                    console.log(e);
                })).data;
        }
    }
}
```

#### main.js
```javascript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import mixins from './mixins'
const app = createApp(App);
app.use(router).mixin(mixins).mount('#app')
```

#### component.vue
```javascript
    //this.$api 로 사용가능
    methods:{
        async getList(){
             this.productList = await this.$api("https://afc29c62-4c55-496f-9383-4fd2bcce3c67.mock.pstmn.io/list", "get");
        }
    },
```

### mixin 을 통해 컴포넌트에서만 사용

#### api.js
```javascript
import axios from 'axios';

export default {
  mounted() {
    console.log('믹스인 mounted');
  },
  unmounted() {
    console.log('믹스인 unmounted');
  },
  methods: {
    async $callAPI(url, method, data) {
      return (await axios({
        method: method,
        url,
        data
      }).catch(e => {
        console.log(e);
      })).data;
    }
  }
}
```

#### MixinComponent.vue

```
<template>
  <div></div>
</template>

<script>
import ApiMixin from '../api.js';
export default {
  mixins: [ApiMixin], //사용할 믹스인 파일을 배열로 등록
  data() {
    return {
      productList: []
    };
  },
  async mounted() {
    this.productList = await this.$callAPI("https://ada1e106-f1b6-4ff2-be04-e311ecba599d.mock.pstmn.io/list","get");
    console.log(this.productList);
  }
}
</script>
```

## 8.장 Vuex 관련

#### main.js 에 store 등록
*    import store from './store' //Vuex 저장소 추가
*    app.use(store)

#### store.js
```javascript
import {
  createStore
} from 'vuex'

const store = createStore({
  state() {
    return {
      count: 0,
      cart: [{
        product_id: 1,
        product_name: "아이폰 거치대",
        category: "A"
      }]
    }
  },
  getters: {
    cartCount: (state) => {
      return state.cart.length;
    }
  },
  mutations: {
    increment(state) {
      state.count++
    }
  },
  actions: {
    increment(context) {
      //비동기 처리 로직 수행 가능
      context.commit('increment')
    }
  }
})

export default store;
```

#### StoreAccess.vue - Component에서 사용
```
<template>
  <p>Count : {{count}}</p>
  <p>cartCount : {{cartCount}}</p>
  <button type="button" @click="increment">Increment</button>
</template>
<script>
export default {
  computed: {
    count() {
      return this.$store.state.count;
    },
    cartCount() {
      return this.$store.getters.cartCount;
    }
  },
  methods: {
    increment() {
     this.$store.commit('increment');
   }
  }
}
</script>
```
___
## 9장. V-Model 관련

### vue2 version
#### v-model 은 v-bin:value 와 v-on:input 의 조합으로 바꿀 수 있음
- (1) input 태그에는 value / input
- (2) checkbox 태그에는 checked / change
- (3) select 태그에는 value / change

```javascript
// parent
<div>
  <my-input v-model="inputText"></my-input>
</div>

// child
<template>
  <input :value="value" @input="onInput">
</template>
<script>
export default {
  props: ['value'],
  methods: {
    onInput(event) {
      this.$emit('input', event.target.value);
    }
  }
}
</script>

```

### vue3 version
```javascript
// parent
<template>
  <div>
    <my-input v-model="inputText"></my-input>
  </div>
</template>

<script>
export default {
  data() {
    return { inputText: '' }
  }
}
</script>

// child
<template>
  <input :value="modelValue" @input="onInput">
</template>

<script>
export default {
  props: ['modelValue'],
  methods: {
    onInput(event) {
      this.$emit('update:modelValue', event.target.value);
    }
  }
}
</script>
```

### vue2 v-model with select
```javascript
//parent

<template>
  <div>
    <child-vue v-model="inputText"></child-vue>
    <button type="button">{{ inputText }}</button>
  </div>
</template>

<script>
import ChildVue from './Child.vue';
export default {
  name: 'ParentVue',
  components: {
    ChildVue,
  },
  data() {
    return { inputText: '' }
  }
}
</script>


//child
<template>
  <div>
    <div>Selected: {{ selected }}</div>

    <select :value="selected" @change="updateInput">
      <option disabled value="">Please select one</option>
      <option>A</option>
      <option>B</option>
      <option>C</option>
    </select>

  </div>
</template>

<script>
export default {
  name: 'ChildVue',
  props: ['value'],
  emmits: ['input'],
  data: () => ({
    selected: '',
  }),
  methods: {
    updateInput: function (event) {
      this.selected = event.target.value;
      this.$emit('input', event.target.value);
    }
  }
}
</script>
```