## 属性和域（Properties and Fields）
### 声明属性
Kotlin中的类可以有属性。他们可以使用_var_关键字被声明为可变，也可以用_val_关键字声明为只读。
```java
public class Address {
    public var name: String = ...
    public var street: String = ...
    public var city: String = ...
    public var state: String? = ...
    public var zip: String = ...
}
```
使用一个属性，我们可以简单的用它名字的指向它，就像Java中的域（field）一样：
```java
fun copyAddress(address: Address): Address {
    val result = Address() // 在kotlin中没有new关键字
    result.name = address.name // 存取器被调用（accessors are called）
    // ...
    return result
}
```

***

### 访问器和修改器（Getters and Setters）
声明属性的完整语法如下：
```java
var <propertyName>: <PropertyType> [= <property_initializer>]
    [<getter>]
    [<setter>]
```