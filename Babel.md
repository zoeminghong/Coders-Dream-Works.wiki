## Babel

使用ES6语法，必须安装

```javascript
npm install babel-preset-es2015
//.babelrc
{
	"presets": ["es2015"]
}

```

"presets"

这个是babel6新加的，就是代表需要启动什么样的预设转码，在babel中，预设了6中，分别是es2015  ,stage-0 , stage-1 ,stage-2 , stage-3 ,React

- [stage-0](https://babeljs.io/docs/plugins/preset-stage-0/) - Strawman: just an idea, possible Babel plugin.
- [stage-1](https://babeljs.io/docs/plugins/preset-stage-1/) - Proposal: this is worth working on.
- [stage-2](https://babeljs.io/docs/plugins/preset-stage-2/) - Draft: initial spec.
- [stage-3](https://babeljs.io/docs/plugins/preset-stage-3/) - Candidate: complete spec and initial browser implementations.
- stage-4 - Finished: will be added to the next yearly release.

详见：[https://babeljs.io/docs/plugins/](https://babeljs.io/docs/plugins/)

#### 数组解构

```javascript
var [a, b, c] = [1, 2, 3];
```

本质上，这种写法属于“模式匹配”，只要等号两边的模式相同，左边的变量就会被赋予对应的值。

```javascript
let [foo, [[bar], baz]] = [1, [[2], 3]];
foo // 1
bar // 2
baz // 3

let [ , , third] = ["foo", "bar", "baz"];
third // "baz"

let [x, , y] = [1, 2, 3];
x // 1
y // 3

let [head, ...tail] = [1, 2, 3, 4];
head // 1
tail // [2, 3, 4]

let [x, y, ...z] = ['a'];
x // "a"
y // undefined

```

```JavaScript
let [x, y] = [1, 2, 3];
x // 1
y // 2

let [a, [b], d] = [1, [2, 3], 4];
a // 1
b // 2
d // 4
```

解析不成功就返回undefined，如果右边不是数组，则会报错

造成解析不成功的原因是**右边结构数据小于左边的范围**

解构适用于var，let，const

set数据类型也可以解构

```javascript
let [x, y, z] = new Set(["a", "b", "c"]);
x // "a"
```

##### 默认值

如果一个数组成员不严格等于undefined，默认值是不会生效的

ES6内部使用严格相等运算符（===），判断一个位置是否有值

```javascript
var [x = 1] = [undefined];
x // 1

var [x = 1] = [null];
x // null
```

默认值可以引用解构赋值的其他变量，但该变量必须已经声明

```javascript
let [x = 1, y = x] = [];     // x=1; y=1
let [x = 1, y = x] = [2];    // x=2; y=2
let [x = 1, y = x] = [1, 2]; // x=1; y=2
let [x = y, y = 1] = [];     // ReferenceError
```

##### 对象的解构赋值

```javascript
var { foo, bar } = { foo: "aaa", bar: "bbb" };
foo // "aaa"
bar // "bbb"
```

对象的解构与数组有一个重要的不同。数组的元素是按次序排列的，变量的取值由它的位置决定；而对象的属性没有次序，变量必须与属性同名，才能取到正确的值。

如果变量名与属性名不一致，必须写成下面这样。

```javascript
var { foo: baz } = { foo: 'aaa', bar: 'bbb' };
baz // "aaa"

let obj = { first: 'hello', last: 'world' };
let { first: f, last: l } = obj;
f // 'hello'
l // 'world'
```

和数组一样，解构也可以用于嵌套结构的对象。

```javascript
var obj = {
  p: [
    'Hello',
    { y: 'World' }
  ]
};

var { p: [x, { y }] } = obj;
x // "Hello"
y // "World"
```

对象的解构也可以指定默认值。

```javascript
var {x = 3} = {};
x // 3

var {x, y = 5} = {x: 1};
x // 1
y // 5

var {x:y = 3} = {};
y // 3

var {x:y = 3} = {x: 5};
y // 5

var { message: msg = 'Something went wrong' } = {};
msg // "Something went wrong"
```
