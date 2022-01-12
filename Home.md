해결방법
>  ㅇㅇ


Props child component

***

* Props 통해 child component 를 re-rendering 하고 싶을 때

1. props 에 전달된 데이터를 바로 쓰지 않고 component에 이용하려면 다른 장치가 필요
-- https://hyeonyeee.tistory.com/97

 key 이용
key를 이용 하려면 Vue에서 제공하는 key에 대해서 알아야 하는데
Vue에서 key는 각 특정 component에 특정 값을 매핑해 두는데 이게 key라고 볼 수 있다.
그래서, key가 동일하면 component가 변하지 않지만
key가 변하면 Vue는 예전 component 를 지우고 새로운 component를 만듭니다.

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