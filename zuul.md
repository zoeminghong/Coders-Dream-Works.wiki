### 深入学习

### Zuul RequestContext

要在过滤器之间传递信息，Zuul使用RequestContext。其数据按每个请求特定的ThreadLocal保存。有关在哪里路由请求，错误和实际HttpServletRequest和HttpServletResponse的信息存储在那里。RequestContext扩展ConcurrentHashMap，所以任何东西都可以存储在上下文中。FilterConstants包含由Spring Cloud Netflix安装的过滤器使用的密钥

### 强制Zuul不处理编码

```yaml
 zuul:
  forceOriginalQueryStringEncoding: true
```

### @EnableZuulProxy与@EnableZuulServer

@EnableZuulServer你添加的任何 ZuulFilter 类型 实体类都会被自动加载， 和使用 @EnableZuulProxy 一样，但不会自动加载任何代理过滤器（不会进行反向代理）。

在以下例子中, Zuul服务中的路由仍然是按照 “zuul.routes.*”指定, 但是没有服务发现和代理, 因此”serviceId”和”url”配置会被忽略. 比如:

```
application.yml
 zuul:
  routes:
    api: /api/**

```

匹配所有的 “/api/**” 给Zuul过滤器链.

### Tips

zuul在处理请求的时候，会将请求查询参数先解码方便zuul对其进行处理，当处理完传递给服务端的时候，会再次进行编码，如果使用JavaScript中的encodeURIComponent()进行编码可能出现于zuul中的解码内容不一致的问题，虽然正常情况下不会出现什么问题，但还是不推荐使用。