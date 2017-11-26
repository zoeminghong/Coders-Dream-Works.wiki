### Spring提供了五种自动装配的类型
1. no：顾名思义， 显式指明不使用Spring的自动装配功能
2. byName：根据属性和组件的名称匹配关系来实现bean的自动装配
3. byType：根据属性和组件的类型匹配关系来实现bean的自动装配，有多个适合类型的对象时装配失败
4. constructor：与byType类似是根据类型进行自动装配，但是要求待装配的bean有相应的构造函数
5. autodetect：利用Spring的自省机制判断使用byType或是constructor装配

###定义Bean的方式
1. 基于XML的bean定义（需要提供setter方法）
2. 基于注解的bean定义（不需要提供setter方法）
3. 基于Java类的bean定义（需要提供setter方法）

### spring IoC容器意义
将对象-对象的关系进行了解耦，变成了对象-IoC容器-对象。

### IoC有哪些主要容器，区别是什么？
BeanFactory和ApplicationContext。

BeanFactory实现的是最基础的功能。像getBean()这样的方法。在使用容器的时候，使用转义符“&”来得到BeanFactory。以区分BeanFactory与BeanFactory产生的对象。XmlBeanFactory是最底层的实现。

ApplicationContext在BeanFactory的基础之上，增添了一些功能。如：支持不容的信息源、访问资源、支持应用事件等。FileSystemXmlApplicationContext是最常用的。

### IoC如何进行对象管理？

BeanDefinition来管理spring应用中各个对象之间的依赖关系。其抽象了我们对Bean的定义，依赖反转功能都是围绕这个BeanDefinition的处理来完成。

### 什么是双亲IoC容器？有什么意义？

当前容器可以与父容器关联，即可以存在两个容器，可以通过ConfigurableApplicationContext或ConfigurableBeanFactory来实现，一般是双亲IoC容器存在setParent及setParentBeanFactory两个方法。

这样子容器就可以引用父容器中的bean，但是父容器是不能够引用子容器中的bean的，并且各个子容器中定义的bean是互不可见的，这样也可以避免因为不同的插件定义了相同的bean而带来的麻烦。

### BeanFactory与FactoryBean？

BeanFactory是IoC容器的抽象工程。

FactoryBean是一个能产生或者修饰对象生成的工程Bean，其实现与工厂模式和修饰器模式类似。

### single与prototype？

single：spring IOC容器中只会存在一个共享的bean实例，并且所有对bean的请求，只要id与该bean定义相匹配，则只会返回bean的同一实例。

prototype：每一次请求（将其注入到另一个bean中，或者以程序的方式调用容器的getBean()方法）都会产生一个新的bean实例，相当与一个new的操作，对于prototype作用域的bean，有一点非常重要，那就是Spring不能对一个prototypeBean的整个生命周期负责，容器在初始化、配置、装饰或者是装配完一个prototype实例后，将它交给客户端，随后就对该prototype实例不闻不问了。

### BeanDefinition？

BeanDefinition在xml文件中是<bean>标签的存在，在注解中是@Bean的存在。其就是POJO对象在IoC容器中的抽象。

初始化过程

1、Resource定位：BeanDefinition的资源定位，由ResourceLoader来完成。

2、载入：把用户定义好的Bean表示成IoC容器内部的数据结构，即BeanDefinition。由BeanDefinitionReader来完成。

3、注册：注册BeanDefinition的过程，由BeanDefinitionRegistry完成。将BeanDefinition注册到一个HashMap中。

### 依赖注入？

依赖注入与Bean的初始化时两个独立的过程，一般依赖注入发生在第一次getBean()向容器索取Bean的时候；但也可以通过一个预实例化的配置，来进行提前注入，就是lazyinit属性。

从HashMap中获取Bean的配置信息，将其实例化的过程。中间使用了CGLIB和JDK等反射方式对Bean进行实例化。

### Bean在IoC容器中的生命周期

1. Bean实例的创建
2. 为Bean实例设置属性
3. 调用Bean的初始化方法
4. 应用可以通过IoC容器使用Bean
5. 当容器关闭时，调用Bean的销毁方法

### Bean的依赖检查

由于存在第一次依赖注入不成功的情况，spring就提供了应用检查手否注入成功方式。只需要在Bean定义中设置dependency-check属性来指定检查模式即可，存在none、simple、object、all四种模式，默认是none。如果不满足要求，就会抛出异常。

### AOP的目的

将重复的操作代码抽取出来单独维护，比使用继承的方式更加简单，而且解耦。

在AOP实现中核心技术是动态代理。

### AOP的Advice通知

BeforeAdvice、AfterAdvice、ThrowsAdvice。分别是目标方法调用前、调用后、抛出异常的时候调用

### AOP的Pointcut切点

使用JDK动态代理完成

### AOP的Advisor通知器

是将advice和pointcut结合起来，这个结合使用了IoC容器配置AOP应用。

### AOP实现流程

为目标对象建立代理对象（使用JDK或者CGLIB方式）

启动代理对象的拦截器来完成各种横切面的织入（织入是通过一系列的Adapter实现），从而使AOP横切面与代理模式有效结合。

在AOP实现过程中主要是代理对象的生成，是通过配置和调用ProxyFactoryBean来完成这个任务。

