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