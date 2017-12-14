### Components

#### 注意点

组件可以嵌套其他的组件

组件中data要是function模式

```javascript
{
  data(){
    return {message:"hello"}
  }
}
```

在一个.vue的组件中，调用另一个.vue组件，这样的情况下，存在数据沟通的问题，如何解决这个问题呢？

首先要说明的是调用者是父组件，被调用者是子组件

父组件传递数据给子组件，使用props属性，其是单数据流向的，所以也就是说，不要去改变prop中的数据值，没有意义

通常有两种改变 prop 的情况：

1. prop 作为初始值传入，子组件之后只是将它的初始值作为本地数据的初始值使用；
2. prop 作为需要被转变的原始值传入。

```javascript
props: ['size'],
computed: {
  normalizedSize: function () {
    return this.size.trim().toLowerCase()
  }
}
```

父组件中发送

```html
<html>
<hello message="I have a message"></hello>
</html>
<script>
  import Hello from './components/Hello'

  export default {
    name: 'app',
    components: {
      Hello
    }
  }
</script>
```

子组件中接受

```html
<div>{{message}}</div>
export default {
  name: 'hello',
  props:['message']
}
```

如果是直接使用template的方式呢？

```html
<html>
<hello a="I have a message"></hello>
</html>
<script>
Vue.extend({
   props: ['a'],
   template: '<div>{{ a }}</div>'
})
</script>
```

如果使用`text/x-template`方式呢？

```html
<script type="text/x-template" id="hello-world-template">
  <p>Hello hello hello</p>
</script>
<script>
Vue.component('hello-world', {
  template: '#hello-world-template'
})
</script>
```

如果props中是驼峰式命名，则在html中是-分隔

```html
<child my-message="hello!"></child>
<script>
Vue.component('child', {
  // camelCase in JavaScript
  props: ['myMessage'],
  template: '<span>{{ myMessage }}</span>'
})
</script>
```

什么时候使用**事件绑定的方式**传递呢？

当传递给子组件的不是一个常量，而是一个变量的时候，就要使用事件绑定，否则就是无效的

```html
<div>
  <input v-model="parentMsg">
  <br>
  <child v-bind:my-message="parentMsg"></child>
</div>
<script>
new Vue({
  el: '#demo-2',
  data: {
    parentMsg: 'Message from parent'
  },
  components: {
    child: {
      props: ['myMessage'],
      template: '<span>{{myMessage}}</span>'
    }
  }
})
</script>
```

反过来，子组件传递数据到父组件，使用**自定义事件**方式

注：子组件不能直接传递数据给父组件，只能能提示父组件该去做什么操作了

子组件代码

```javascript
<div><i class="icon-plus" v-on:click="plus(item)"></i></div>
methods: {
    plus:function (item) {
      item.count++;
      this.$emit('change')
    }
 }
```

父组件代码

```html
<hello message="you have a message" v-on:change="changeCount"></hello>
<script>
import Hello from './components/Hello'

export default {
  name: 'app',
  props: ['message'],
  data(){
    return{total:0}
  },
  components: {
    Hello
  },
  methods: {
    changeCount: function () {
      this.total += 1;
    }
  }
}
</script>
```

如果非父子组件之间通信要怎么做？

使用状态管理模式，也就是vuex插件

slot分发内容是什么意思？

场景：父组件可能要想要根据不同的情况，去影响子组件中的内容。

那么就可以使用slot包裹子组件中的受父组件控制的代码块。

父组件不传递slot的替换内容，也是可以的，slot包裹的内容就是替补内容。

父组件代码

```html
<hello>
<!--这里的就是替换slot中的内容的-->
  <h4>测试slot功能</h4>
</hello>
```

子组件代码

```html
<slot>我是替补内容，这部分内容会被替换</slot>
```

作用域卡槽

场景：在父组件中确定子组件中的镶嵌的模板类型（也可以说slot的替换内容来自于其他的重用template），但是子组件还可以控制该模板中的数据，从而实现定制化。

子组件代码

```html
<div class="child">
  <slot text="hello from child"></slot>
</div>
```

父组件代码

```html
<div class="parent">
  <child>
    <template scope="props">
      <span>hello from parent</span>
      <span>{{ props.text }}</span>
    </template>
  </child>
</div>
```

结果

```html
<div class="parent">
  <div class="child">
    <span>hello from parent</span>
    <span>hello from child</span>
  </div>
</div>
```

案例说明

案例1：

父组件代码

```html
<my-awesome-list :items="items"><!--使用prop的方式传递参数给子组件-->
  <!-- 作用域插槽也可以在这里命名 -->
  <template slot="item" scope="props"> <!--scope中的props参数来自于子组件中的<slot>中的属性-->
    <li class="my-fancy-item">{{ props.text }}</li>
  </template>
</my-awesome-list>
```

子组件代码

```html
<ul>
  <slot name="item"
    v-for="item in items"
    :text="item.text"><!--这里的items就是来自于父组件的prop传递-->
    <!-- fallback content here -->
  </slot>
</ul>
```

v-show不支持template的方式

在v-model存在的情况下，添加lazy特性，从而将数据改到了在change事件中发生

```html
<input v-model="msg" lazy>
```

debounce可以设置一个最小的延时，单位是毫秒

```html
<input v-model="msg" debounce=“5000”>
```

orderBy与filterBy可以很好的排序和过滤器

**v-bind**

该指令用于响应更新HTML特性，将一个或多个attribute，或者一个组件的prop动态绑定到表达式

```html
<img v-bind:src="imagesrc">
<img :src="imagesrc">//简写
```

绑定class和style

```html
<div :class="[classA,{classB:isB,classC:isC}]"></div>
var demo=new Vue({
	el:"example",
	data:{
		classA:"a",
		isB:true,
		isC:false
	}
})
```

Key-value的方式可以使用bool值去指定是否显示该属性

没有参数的时候

```html
<div v-bind="{id:proper1,class:proper2}"></div>
```

id与class是div的属性，其value值源于data

[vue + webpack 起手式](http://blog.csdn.net/sinat_17775997/article/details/52751619)

### VueX

#### 常规使用

Main.js

```javascript
import Vue from 'vue'
import VueResource from 'vue-resource'
import App from './App'
// 引入store
import store from './store'

Vue.use(VueResource);
var vm = new Vue({
  el: '#app',
  store,
  template:'<App/>',
  components: { App }

});

```

store/index.js

```javascript
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex)

export default new Vuex.Store({
  state: {
    counts: 0
  },
  mutations: {
    increment: function (state) {
      state.counts++;
    },
    decrement: function (state) {
      state.counts--;
    }
  },
  // 触发mutation中的方法
  actions: {
    increment (context) {
      context.commit('increment')
    },
    decrement (context) {
      context.commit('decrement')
    }
  }
})

```

使用与调用

```html
<template>
  <form>
	{{balance}}
  </form>
</template>

<script>
  export default {
    name: 'hello',  
    computed: {
//    返回store中的值
      balance () {
        return this.$store.state.counts
      }
    },
    methods: {
      plus: function (item) {
        //触发vuex的action
        this.$store.dispatch('increment')
      },
      minus: function (item) {
        //触发vuex的action
        this.$store.dispatch('decrement')
      }
    }
  }
</script>

```