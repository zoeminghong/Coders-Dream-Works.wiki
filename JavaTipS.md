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

### 使用正则表达式获取匹配的内容
```java
String str="2012-08-12 2012-12 abcde 2012-08-23 ";  
String regex = "\\d{4}[ /-]{1}\\d{2}([ /-]{1}\\d{2})?"; //正则表达式  
Pattern pattern = Pattern.compile(regex);   
Matcher m = pattern.matcher(str);  
List<String> matchRegexList = new ArrayList<String>();  
while(m.find()){  
    matchRegexList.add(m.group());  
}  
```

### 获取所有注解
`ClassUtils.getAllInterfaces(handler);`

### &运算
与运算，基于二进制运算，a、b都为1的时候，才为1
`System.out.println(Math.abs(sql.hashCode() & 0x7fffffff));`
很好的防止了int为负数时，abs值范围超过32位的问题

### @PathVariable
参数为空字符串=》路径就存在错误了  可以忽视考虑
NULL=》为“NULL”字符串 字符串是合理的，可以忽视