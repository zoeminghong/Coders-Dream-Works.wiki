### call()方法

语法：call([thisObj[,arg1[, arg2[,   [,.argN]]]]]) 
定义：调用一个对象的一个方法，以另一个对象替换当前对象。 
说明： 
call 方法可以用来代替另一个对象调用一个方法。call 方法可将一个函数的对象上下文从初始的上下文改变为由 thisObj 指定的新对象。 
如果没有提供 thisObj 参数，那么 Global 对象被用作 thisObj。 

```javascript
module.exports = function(type, url, data, fn, tokenFlag, errFn) {

 // 分发显示加载样式任务
 this.$store.dispatch('show_loading');

 if (tokenFlag !== true) {
  data.token = this.$store.state.user.userinfo.token;
 }

 if (type === 'get') {
  var datas = {
   params: data
  };
 } else {
  var datas = data;
 }

 Vue.axios[type](url, datas).then((res) => {
  if (res.data.status === 200) {
   // console.dir(res.data);
   fn(res.data.data);
  } else {

   // 调用全局配置错误回调
   cbs.statusError.call(this, res.data);

   if (tokenFlag === true) {
    errFn && errFn.call(this);
   }
  }
  this.$store.dispatch('hide_loading');
 }).catch((err) => {

  //调用全局配置错误回调
  // console.log(err);

  this.$store.dispatch('hide_loading');
  cbs.requestError.call(this, err);

  errFn && errFn.call(this);
 });

};
```

调用

```javascript
ajax.call(this, 'post', '/Login/login', data, fn, true, errFn);
```

这里就是ajax对象替换this对象，让ajax中的方法，交给this对象进行使用，也就是说this对象可以使用ajax中的方法，有点继承的意思在里面