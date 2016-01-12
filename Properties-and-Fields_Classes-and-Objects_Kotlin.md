## 属性和字段（Properties and Fields）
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
初始化器，访问器和修改器都是可选的。如果可以从初始化器或者所重写的基类成员推测出来，属性类型是可选的。  
例子：
```java
var allByDefault: Int? // 错误：需要显式初始化器，可推测的访问器和修改器
var initialized = 1 // 有类型Int，默认访问器和修改器
```
只读属性的完整语法和可变属性在两方面不一样：它以val开头而不是var，并且不需要修改器：
```java
val simple: Int? // Int类型，默认访问器，必须在构造函数中初始化
val inferredType = 1 //Int类型，默认访问器
```
我们可以写自定义存取器（accessor），它和普通函数非常像。下面为一个自定义访问器的例子：
```java
val isEmpty: Boolean
    get() = this.size == 0
```
自定义修改器如下：
```java
var stringRepresentation: String
    get() = this.toString()
    set(value) {
        setDataFromString(value) // 解析字符串，对其他属性赋值
    }
```
按照惯例，修改器参数的名字为**value**，但是如果你喜欢的话你可以选择一个不同的名字。  
  

如果你想改变存取器的可见性或者注释它，你不用改变默认实现，而是定义存取器而不是他的体：
```java
var setterVisibility: String = "abc" // 需要初始化器，非空类型
    private set // 修改器是私有的，有默认的实现

var setterWithAnnotation: Any?
    @Inject set // 用Inject注释修改器
```
  
**后备字段（Backing Fields）**  
Kotlin中的类没有字段。但是，有的时候在使用自定义存取器的时候很有必要用到后备字段。为了这些目的，Kotlin使用**field**修饰符提供一个可以被存取的自动后备字段。
  
  
