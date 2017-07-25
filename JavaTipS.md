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

### 静态方法不能使用E
```java
public static <E> E getE(Page<E>page){}
```
以上的格式是不存在的，因为E是要在对象层级才会被指定，在类的层级是无法进行指定的