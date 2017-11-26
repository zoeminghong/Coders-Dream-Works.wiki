## Webpack

#### webpack optput里的chunkFilename干什么用的 ？

```javascript
{
    entry: {
        "index": "pages/index.jsx"
    },
    output: {
        filename: "[name].min.js",
        chunkFilename: "[name].min.js"
    }
}
```

生成出来的文件名为index.min.js。

chunkname我的理解是未被列在entry中，却又需要被打包出来的文件命名配置。什么场景需要呢？我们项目就遇到过，在按需加载（异步）模块的时候，这样的文件是没有被列在entry中的，如使用CommonJS的方式异步加载模块：

```javascript
require.ensure(["modules/tips.jsx"], function(require) {
    var a = require("modules/tips.jsx");
    // ...
}, 'tips');
```

异步加载的模块是要以文件形式加载哦，所以这时生成的文件名是以chunkname配置的，生成出的文件名就是tips.min.js。

（require.ensure() API的第三个参数是给这个模块命名，否则 chunkFilename: "[name].min.js" 中的 [name] 是一个自动分配的、可读性很差的id，这是我在文档很不起眼的地方811发现的。。。）

#### extract-text-webpack-plugin的作用

> 有时候我们JS文件中用到了css文件，但我们又不想将css文件也编译成js文件，所以就需要改插件进行排除

```javascript
var ExtractTextPlugin = require('extract-text-webpack-plugin');
module.exports = function (){
    return {
        entry: './app/index.js',
        output: {
            path: './dist',
            filename: 'bundle.js'
        },
        module: {
            rules: [{
                test: /\.css$/,
                exclude: /node_modules/,
                loader: ExtractTextPlugin.extract({
                    loader: 'css-loader?sourceMap'
                })
            }]
        },
        devtool: 'source-map',
        plugins: [
            new ExtractTextPlugin({ filename: 'bundle.css', disable: false, allChunks: true })
        ]
    }
}

```

#### 一个热部署工程

##### package.json

```json
{
  "name": "webpack-demo",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "webpack-dev-server --hot --inline",
    "build": "webpack",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "babel-cli": "^6.18.0",
    "babel-preset-es2015": "^6.18.0",
    "css-loader": "^0.26.1",
    "express": "^4.14.0",
    "extract-text-webpack-plugin": "^2.0.0-beta.4",
    "webpack": "^2.2.0-rc.3",
    "webpack-dev-middleware": "^1.9.0",
    "webpack-dev-server": "^1.16.2"
  },
  "dependencies": {
    "lodash": "^4.17.4"
  }
}

```

##### .babelrc

```json
{
  "presets": ["es2015"]
}
```

##### Webpack.conf.js

```javascript
/**
 * Created by gjason on 2017/1/10.
 */
var path = require('path');
module.exports = {
    entry:path.resolve(__dirname, './app/index.js'),
    output: {
        publicPath: "/dist/",//publicPath设置为webpack-dev-server服务器下资源目录的相对路径
        path:path.resolve(__dirname, './build'),//Path设置为webpack-dev-server服务器下资源目录的绝对路径，相对路径其实也是可以的
        filename: 'bundle.js',
    },
    // 资源服务器，实现热加载
    devServer:{
        historyApiFallback:true,
        hot:true,
        inline:true,
        progress:true,
        port:8080 //端口你可以自定义
    }
};
```

#### devserver配置选项功能描述

contentBase
默认webpack-dev-server会为根文件夹提供本地服务器，如果想为另外一个目录下的文件提供本地服务器，应该在这里设置其所在目录（本例设置到“public"目录）

port
设置默认监听端口，如果省略，默认为”8080“

inline
设置为`true`，当源文件改变时会自动刷新页面

colors
设置为`true`，使终端输出的文件为彩色的

historyApiFallback
在开发单页应用时非常有用，它依赖于HTML5 history API，如果设置为`true`，所有的跳转将指向index.html

#### __dirname

“__dirname”是Node.js中的一个全局变量，它指向当前执行脚本所在的目录

#### 添加了html-webpack-plugin

package.json

```json
{
  "name": "webpack-demo",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "webpack-dev-server --hot --inline",
    "build": "webpack",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "babel-cli": "^6.18.0",
    "babel-preset-es2015": "^6.18.0",
    "css-loader": "^0.26.1",
    "express": "^4.14.0",
    "extract-text-webpack-plugin": "^2.0.0-beta.4",
    "html-webpack-plugin": "^2.26.0",
    "webpack": "^2.2.0-rc.3",
    "webpack-dev-middleware": "^1.9.0",
    "webpack-dev-server": "^1.16.2"
  },
  "dependencies": {
    "lodash": "^4.17.4"
  }
}

```

index.tmpl.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Webpack Sample Project</title>
</head>
<body>
<div id='root'>
</div>
</body>
</html>
```

Webpack.conf.js

```javascript
/**
 * Created by gjason on 2017/1/10.
 */
var path = require('path');
var webpack = require('webpack');
var HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
    entry: path.resolve(__dirname, './app/index.js'),
    output: {
        // publicPath: "/build/",//publicPath设置为webpack-dev-server服务器下资源目录的绝对路径
        path: './build',
        filename: 'bundle.js',
    },
    plugins: [
        new HtmlWebpackPlugin({
            template: __dirname + "/app/index.tmpl.html",
            filename:'test.html'
        }),
        new webpack.HotModuleReplacementPlugin()//热加载插件
    ],
    // 资源服务器，实现热加载
    devServer: {
        historyApiFallback: true,
        hot: true,
        inline: true,
        progress: true,
        colors:true,
        port: 9090 //端口你可以自定义
    }

};
```

