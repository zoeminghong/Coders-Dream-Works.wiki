#### 常见内容

文件后缀.py

注释使用#

编译py文件命令`python [文件名称]`

#### 引入模块方式

```python
import res
from myfile import title
reload(res)
```

reload

作用：对已经加载的模块进行重新加载，一般用于原模块有变化等特殊情况，reload前该模块必须已经import过。

> reload会重新加载已加载的模块，但原来已经使用的实例还是会使用旧的模块，而新生产的实例会使用新的模块；reload后还是用原来的内存地址；不能支持from。。import。。格式的模块进行重新加载。

在命令行中还可以使用exec

```shell
exec(open('script1.py').read())
```

