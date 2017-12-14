#### 使用webpack命令

```shell
cnpm install webpack -g
或者
cnpm install webpack --save-dev
```

#### webpack打包的方式

```shell
 webpack hello.js hello.bundle.js
```

#### 执行webpack命令的方式有哪些？

1. CMD的方式
2. package.json文件配置

在scripts添加执行命令

```json
"scripts": {
"webpack":webpack --config webpack.config.js --progress --display-modules --colors --display-reasons
}
```

接着在命令行执行

```shell
npm run webpack
```

#### webpack.config.js配置

webpack.config.js是其webpack默认的配置文件，其要放在工程的根目录下面，如果重命名为其他文件名称，则在命令行中使用

```javascript
//webpack.dev.config.js是重命名后的名称
webpack --config webpack.dev.config.js
```

```javascript
module.exports={
    //指定入口文件路径
    entry:"./src/script/main.js",
    //入口文件处理后放置于哪里的路径
    output:{
        //文件放置的文件夹路径
        path:'./dist/js',
        //文件在path之后的路径及名称
        filename:'bundle.js'
    }
}
```

关于entry

entry是指定js的入口文件，如果是单页面应用可以使用一个或多个JS文件就可以了

```javascript
module.exports={
    //入口文件路径
    entry:["./src/script/main.js","./src/script/a.js"],
    //入口文件处理后放置于哪里的路径
    output:{
        //文件放置的文件夹路径
        path:'./dist/js',
        //文件在path之后的路径及名称
        filename:'bundle.js'
    }
}
```

> 这个时候打包情况是这样的：entry中指定的文件**都**会被打入到bundle.js中

当然，肯定会碰到多页面的应用场景，这个时候就要使用如下了

```javascript
module.exports = {
    //入口文件路径
    entry: {
        main: "./src/script/main.js",
        a: "./src/script/a.js"
    },
    //入口文件处理后放置于哪里的路径
    output: {
        //文件放置的文件夹路径
        path: './dist/js',
        //文件在path之后的路径及名称
        filename: '[name].bundle.js'
    }
}
```

**chunks存在多个占位符**

name：指entry中的key

hash：执行webpack命令是会产生一个Hash值

chunkhash：每一个文件都有一个hash值，其会随文件内容的变化而变化，有点类似于git的原理

#### 如何动态的在Html中载入其实际需要的JS文件内容？

使用html-webpack-plugin插件

```shell
cnpm install html-webpack-plugin
```

```javascript
//引入html-webpack-plugin
var htmlWebpackPlugin=require('html-webpack-plugin');
module.exports = {
    //入口文件路径
    entry: {
        main: "./src/script/main.js",
        a: "./src/script/a.js"
    },
    //入口文件处理后放置于哪里的路径
    output: {
        //所有编译后的文件放置的文件夹路径，包括html等
        path: './dist/js',
        //文件在path之后的路径及名称，只是js文件
        filename: '[name].[chunkhash].js',
        //打包的时候会在js引用中加上这个地址,一般是在发布的时候，不是在同一个服务器环境下，使用http等方式访问
        publicPath:'http://cdn.baidu.com'
    },
    plugins:[
        //使用和配置html-webpack-plugin
        new htmlWebpackPlugin()
    ]
}
```

如上的操作就会发现编译后的文件夹中index.html存在两个打包后的js文件路径，需要注意的是这个index.html文件是插件自动生成的，而不是基于用户自己的index.html文件

#### 如何与用户文件建立关联呢？

```javascript
    plugins:[
        new htmlWebpackPlugin({
          //设置模版文件路径，就可以生成的文件基于该模版
            template:'index.html'
        })
    ]
```

```javascript
    plugins:[
        //使用和配置html-webpack-plugin
        new htmlWebpackPlugin({
            //设置模版文件路径，就可以生成的文件基于该模版
            template:'index.html',
            //指定html的输出时候的文件名,其也存在与js的三种占位符
            filename:'index-[hash].html',
            //设置JavaScript的标签在哪里输出，head是头部，body是body中引入js，fasle表示entry中的文件不会添加到这个模板中
            inject:'head',
            // 压缩文件
            minify:{
                //删除注释
                removeComments:true,
                collapseWhitespace:true
            }
        })
    ]
```

如何传参数到html中？

```javascript
    plugins:[
        //使用和配置html-webpack-plugin
        new htmlWebpackPlugin({
            //设置模版文件路径，就可以生成的文件基于该模版
            template:'index.html',
            //指定html的输出时候的文件名
            filename:'index.html',
            //设置JavaScript的标签在哪里输出，head是头部，body是body中引入js
            inject:'head',
            title:'webpack is good'
        })
    ]
```

html中配置(支持ejs语法)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
 <!--这样就可以获取htmlWebpackPlugin的任何属性了-->
    <title><%=htmlWebpackPlugin.options.title%></title>
</head>
<body>
<% for(var key in htmlWebpackPlugin){%>
<%=key%>
<%}%>
</body>
</html>
```

如果想要自定义设置html中<script>存放的位置？

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <!--这样就可以获取htmlWebpackPlugin的任何属性了-->
    <title><%=htmlWebpackPlugin.options.title%></title>
    <!--这里是想要引用main.js文件-->
    <script type="text/javascript" src="<%=htmlWebpackPlugin.files.chunks.main.entry%>"></script>
</head>
<body>
<!--这里是想要引用a.js文件-->
<script type="text/javascript" src="<%=htmlWebpackPlugin.files.chunks.a.entry%>"></script>
</body>
</html>
```

并且设置htmlWebpackPlugin中的inject

```javascript
 inject:false
```

> 如果想要使用多个模版的话，就多new 几个htmlWebpackPlugin对象

#### 多页面动态载入需要的js文件

```javascript
/**
 * Created by gege on 2017/2/21.
 */
//引入html-webpack-plugin
var htmlWebpackPlugin=require('html-webpack-plugin');
module.exports = {
    //整个运行环境的上下文，默认是运行该文件的目录，下方的配置的路径都是基于该配置的
    // context:,
    //入口文件路径
    entry: {
        main: "./src/script/main.js",
        a: "./src/script/a.js",
        b:"./src/script/b.js"
    },
    //入口文件处理后放置于哪里的路径
    output: {
        //所有编译后的文件放置的文件夹路径
        path: './dist',
        //文件在path之后的路径及名称
        filename: 'js/[name].[chunkhash].js',
        //打包的时候会在js引用中加上这个地址
        publicPath:'http://cdn.baidu.com'
    },
    plugins:[
        //使用和配置html-webpack-plugin
        new htmlWebpackPlugin({
            //设置模版文件路径，就可以生成的文件基于该模版
            template:'index.html',
            //指定html的输出时候的文件名
            filename:'index.html',
            //设置JavaScript的标签在哪里输出，head是头部，body是body中引入js
            inject:"body",
            title:'webpack is good',
            chunks:["main"]

        }),
        new htmlWebpackPlugin({
            //设置模版文件路径，就可以生成的文件基于该模版
            template:'index.html',
            //指定html的输出时候的文件名
            filename:'a.html',
            //设置JavaScript的标签在哪里输出，head是头部，body是body中引入js
            inject:"body",
            title:'A,webpack is good',
            chunks:["a","main"]
        }),
        new htmlWebpackPlugin({
            //设置模版文件路径，就可以生成的文件基于该模版
            template:'index.html',
            //指定html的输出时候的文件名
            filename:'b.html',
            //设置JavaScript的标签在哪里输出，head是头部，body是body中引入js
            inject:"body",
            title:'B,webpack is good',
            excludeChunks:["b"]
        })
    ]
}
```

> 这里chunks的属性就是用来指定当前filename文件中载入那些js文件，需要注意的是inject不能为空哦。
>
> 使用excludeChunks可以使用排除法导入，这里就是除了b.js外的所有js都导入

#### 如何将js文件内容注入到html页面中，从而减少页面的请求数量？

```javascript
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <!--这样就可以获取htmlWebpackPlugin的任何属性了-->
    <title><%=htmlWebpackPlugin.options.title%></title>
    <!--这里是想要引用main.js文件-->
    <%=compilation.assets[htmlWebpackPlugin.files.chunks.main.entry.substr(htmlWebpackPlugin.files.publicPath.length)].source()%>
</head>
<body>
<!--这里是引入除了main.js外的js文件-->
<%for(var k in htmlWebpackPlugin.files.chunks){%>
<% if(k!='main'){%>
<srcipt type="text/javascript" src="<%=htmlWebpackPlugin.files.chunks[k].entry%>"></srcipt>
<%}%>
<%}%>
</body>
</html>
```

**在webpack.config.js中将inject设为false才可以**

文档地址：[Html-webpack-plugin](https://www.npmjs.com/package/html-webpack-plugin)

#### loader

css文件方面

```shell
cnpm install css-loader style-loader --save-dev
```

方法一

在js中引入的时候，加上loader，注意顺序不能换

```javascript
require('style-loader!css-loader!./style.css')
```

css-loader是使其可以处理css文件，style-loader会将css内容添加到页面的`<style>`标签中

方法二

命令行的方式

```shell
webpack hello.js hello.bundle.js --module-bind 'css=style-loader!css-loader'
```

注意方法一和二不能一起使用，只能选其一，不然命令行会报错

如果

```shell
webpack hello.js hello.bundle.js --module-bind 'css=style-loader!css-loader' --progress --display-modules --display-reasons --watch
```

> 添加--watch，只是会自动更新编译，但不会刷新已经在浏览器的页面，只有F5才能看到最新的编译成果。
>
> --progress查看打包进度
>
> --display-modules显示打包的模块
>
> --display-reasons显示为什么要打包这个文件的原因

方法三：

使用loader的方式配置

```javascript
    module:{
        loaders:[
            {
                test:/\.css$/,
                loader:'style-loader!css-loader'
            }
        ]
    },
```

**使用postcss-loader可以做什么？**

> 可以做一些针对不同浏览器之类的区分处理，对css进行一些快捷处理

Bable安装

```shell
npm install --save-dev babel-loader babel-core
//安装ES的最新版本
npm install --save-dev babel-preset-latest
```

```js
   module:{
        loaders:[
            {
                test:/\.js$/,
                exclude: /node_modules/,
                loader:'babel-loader',
                query:{
                    presets: ["latest"]
                }
            }
        ]
    },
```

query：用于添加参数，这里的preset就是babel中的参数设定，传递参数其实是有两种的，一种就是query这种方式，还有一种就是?的方式

```js
require("./babel-loader?presets=latest");
```

这里设定presets其实还有其他的方式。

1.在工程的根目录下面创建一个.babelrc的文件

```json
{
  presets: ["latest"]
}
```

2.在package.json中添加配置

```json
{
  "babel":{
    presets: ["latest"]
  },
}
```

> 不过以上三种中，选择其一即可，不要过多配置

#### 如何使用绝对路径？

```javascript
//node自带的
var path=require('path');
//此次省略100行代码
module:{
        loaders:[
            {
                test:/\.js$/,
                loader:'babel-loader',
                //解析为绝对路径,__dirname为前缀路径
                exclude:path.resolve(__dirname,"node_modules"),
                include:path.resolve(__dirname,"src"),
                query:{
                    presets: ["latest"]
                }
            }
        ]
    },
```

[http://webpack.github.io/docs/loaders.html](http://webpack.github.io/docs/loaders.html)

[http://webpack.github.io/docs/configuration.html#module-loaders](http://webpack.github.io/docs/configuration.html#module-loaders)

图片处理：

在模版中的最好使用绝对路径地址，否则是不会被文件的file-loader处理的，或者也可以使用如下方式

```html
<img src="${ require(../../assets/bg.png)}">
```

```javascript
            {
                test: /\.(png|jpg|gif|svg)$/i,
                loader: 'file-loader',
                query:{
                    name:'assets/[name]-[hash:5]'
                }
            }
```

url-loader与file-loader其实是差不多的，但其可以做一件事。可以限制图片的限制limit，小于limit值，就不会被打包，而是base64的编码格式表示图片。

```javascript
            {
                test: /\.(png|jpg|gif|svg)$/i,
                loader: 'url-loader',
                query:{
                    name:'assets/[name]-[hash:5]',
                    limit:2000
                }
            }
```
#### resolve

影响模块的解决方案。

resolve.alias

用其它模块或者路径替换一个模块。 
预期是一个对象，这个对象的key是模块的名称，value是一个新的path。它类似于一个替换，但更聪明一点。 
如果key 以结尾,只有精确的部分（不包括）会被替换掉。 
如果value 是一个相对路径，模块将与包含它的文件的路径有关。

resolve.extensions

一个包含模块扩展名的数组。例如，为了发现CoffeeScript 文件，你的数组应该包含字符串".coffee"。

```javascript
  resolve: {
    extensions: ['', '.js', '.vue', '.json'],
    fallback: [path.join(__dirname, '../node_modules')],
    alias: {
      'vue$': 'vue/dist/vue.common.js',
      'src': path.resolve(__dirname, '../src'),
      'assets': path.resolve(__dirname, '../src/assets'),
      'components': path.resolve(__dirname, '../src/components')
    }
  }
```

resolve.fallback

一个目录(或者目录绝对目录的数组)。如果webpack 在 resolve.root 或者 resolve.modulesDirectories 实在找不到某个模块了，会去这个（些）目录中找。