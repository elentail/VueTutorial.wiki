## 목차

1. [Props](#1장-props-관련)
2. [Computed](#2장-computed-관련)
3. [Ref](#3장-ref-관련)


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
#### - Child Component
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
