### 在接口中不用默认方法，而使用实现方式
```java
public interface DewDao<E> {

    default String ds() {
        return "";
    }
}
```
1. 不能返回Class<E>类型
2. 不能进行创建私有方法
3. 不能不能创建变量，只能创建常量
4. 不能使用this