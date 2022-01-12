# 목차

1. [Props](#1장.-Props-관련)
2. [Computed](#2장.-Computed-관련)


---
## 1장. Props 관련

### Props 를 통한 child component update

* 참조 - https://hyeonyeee.tistory.com/97
* key 이용 
    `Vue에서 key는 각 특정 component에 특정 값을 매핑해 두는데 이게 key라고 볼 수 있다
     key가 동일하면 component가 변하지 않지만 key가 변하면 Vue는 예전 component 를 지우고 다시 만든다.`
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