### 快捷键

##### 结束任务

Command+Option+Esc

##### 显示桌面

F11

##### 新建文件夹

shift+command+n

##### 关闭当前软件

command+q

##### 最小化

command+m

##### 隐藏

command+h
cntrol+command+m

##### 重命名文件

单击+回车

##### 强制结束文件

option+command+esc

##### 剪切

option+command+v

##### 刷新

command+r

##### 关闭窗口

command+w

##### 最大化

command+control+f

##### 调出chrome开发者工具

option+command+i

——————

### 软件安装

##### 安装Java

oracle网站下载mac版jdk，并安装

在“终端”查看jdk安装路径

```shell
/usr/libexec/java_home -V 
```

> /Library/Java/JavaVirtualMachines/jdk1.7.0_45.jdk/Contents/Home
> 这就是路径

配置profile文件，在“终端”中

```shell
vim ~/.bash_profile
#追加
JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_45.jdk/Contents/Home
PATH=$JAVA_HOME/bin:$PATH
export PATH
```

:wq!保存退出，校验

```shell
source ~/.bash_profile
java -version
```

##### 安装maven

下载zip的安装包

配置

```shell
 $ vim ~/.bash_profile
#追加
 export M2_HOME=/Users/robbie/apache-maven-3.3.3
 export PATH=$PATH:$M2_HOME/bin
```

生效，校验

```shell
source ~/.bash_profile
mvn -v
```

##### 安装git

在“终端”输入git，就会提示安装，按顺序进行

##### 安装nginx

下面是brew的安装方法：（由于MAC自带ruby，所以安装起来极其轻松）

```shell
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" 
```

> 安装后命令存在 /usr/local/bin/brew
>
> 可能你安装的最后会提示你/usr/local/bin不在系统环境变量中，如果没有提示就直接忽略。提示了只需要将上述路径添加到环境变量中。

nginx安装

```shell
brew install nginx   #（或者 /usr/local/bin/brew install nginx）
```

nginx配置路径

```Shell
/usr/local/etc/nginx/nginx.conf
```

启动nginx

```Shell
sudo nginx /usr/local/etc/nginx/nginx.conf
或
sudo nginx
```

重载配置文件

```shell
sudo nginx -s reload
```

停止nginx

```Shell
sudo nginx -s stop
或
sudo pkill -9 nginx
```

##### 安装Redis

```shell
# 首先安装wget
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install wget
wget http://download.redis.io/redis-stable.tar.gz
tar xvzf redis-stable.tar.gz
cd redis-stable
make
```

一些命令

```shell
# 启动redis
redis-server
# 退出
redis-cli shutdown
# 检查redis是否工作
redis-cli ping
```

[https://redis.io/topics/quickstart](https://redis.io/topics/quickstart)

##### star UML破解

1，打开对应 mac版本的安装包位置，在对应目录/Applications/StarUML.app/Contents/www/license/node/LicenseManagerDomain.js文件。
2，找到文件23行，修改对应下面函数。更改为如下代码：

```javascript
function validate(PK, name, product, licenseKey) {
        var pk, decrypted;
        // edit by 0xcb
        return {
            name: "0xcb",
            product: "StarUML",
            licenseType: "vip",
            quantity: "mergades.com",
            licenseKey: "later equals never!"
        };
        try {
            pk = new NodeRSA(PK);
            decrypted = pk.decrypt(licenseKey, 'utf8');
        } catch (err) {
            return false;
        }
        var terms = decrypted.trim().split("\n");
        if (terms[0] === name && terms[1] === product) {
            return { 
                name: name, 
                product: product, 
                licenseType: terms[2],
                quantity: terms[3],
                licenseKey: licenseKey
            };
        } else {
            return false;
        }
    }
```

3，打开starUML。help>enter license
Name:0xcb
licenseKey:later
 equals never!

##### 安装gawk

```shell
brew install coreutils
brew install gawk
```

##### 安装thrift

```shell
brew install thrift
```

### Tips

##### ssh文件所在

```Shell
/User/gjason/.ssh
```

##### 关闭相关端口

```Shell
lsof -i:端口号
```

#####显示.文件和隐藏文件

在“终端”中输入

```shell
defaults write com.apple.Finder AppleShowAllFiles YES
killall Finder  
```

##### 使用iTerm 2使用经验
双击选中，三击选中整行，四击智能选中（智能规则可配置）
command键使用
> 可以拖拽选中的字符串
> 点击 url：调用默认浏览器访问该网址；
> 点击文件：调用默认程序打开文件；
> 如果文件名是filename:42：会使用打开工具定位到该文件的改行
> 点击文件夹：用finder打开文件夹目录
> 同时按住option键：可以以矩形选中
> command+f：查找，支持正则表达式
> command+;：自动补全
> command+shift+h：使用历史记录
> ⌘+Option+e全屏展示所有的 tab，可以搜索

[https://www.zhihu.com/question/27447370 ](https://www.zhihu.com/question/27447370 )

##### zsh的使用经验

杀进程

```shell
kill emacs
# 按下 tab，变成：
kill 59683
```
别名
```shell
alias -s gz='tar -xzvf'
# 当包含文件名包含gz时，会执行tar -xzvf命令执行
```
##### touch bar 显示不全的问题

设置-》通用-》显示滚动条：滚动时

跳转
不用使用cd进行

通配符搜索
ls *.png查找当前目录下所有 png 文件，ls **/*.png递归查找

##### 关闭、开启spotlight

在 “终端” 中输入如下代码回车即可关闭自带搜索功能：
sudo mdutil -a -i off
删除菜单栏spotlight图标：
cd /System/Library/CoreServices/
sudo mv Search.bundle/ Search2.bundle/
然后在活动监视器退出 SystemUIServer 进程
开启也很简单，再次在终端中输入：
sudo mdutil -a -i off
恢复菜单栏图标:
cd /System/Library/CoreServices/
sudo mv Search2.bundle/ Search.bundle/
然后在活动监视器退出 SystemUIServer 进程

> 但会出现颜色标记失败

### 软件账号
Dayone2
帐号:dayonemac@yeah.net
密码:Dodo2211

### 软件推荐
Scroll Reverse 更改mac上的鼠标和触控板滑动方向

IINA 视频播放器

GO2Shell 方便当前文件开启文件

iterm2 shell

dash 计算机语言API

magnet 自适应应用

FilePane 文件处理

popclip 像手机一样粘贴

typore markdown编辑器

Dropzone  图床

shadowsocks 梯子

snappyapp 截图

ipic 图床

yEd 画图工具

startUML UML图工具

mpv 视频播放器

mindnode 思维导图

alfred [搜索](https://yq.aliyun.com/articles/58990)





