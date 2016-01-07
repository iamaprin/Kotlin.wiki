
# 类和对象
## 类和继承
### 类
Kotlin中的类用关键字_class_声明
```java
class Invoice {
}
```
类的声明由类的名称、类头（指定类型参数，主构造函数等等）和类体组成，由大括号包围。头和体都是可选的；如果类没有主体，大括号可以省略。
```java
class Empty
```
### 构造函数
Kotlin中的类可以有一个**主构造函数**和一个或多个**次构造函数**。主构造函数是类头的一部分：它跟在类名之后（和可选的参数类型）。
```java
class Person constructor(firstName: String) {
}
```
如果主构造函数没有注释或可见修饰符，_constructor_关键字可以被忽略：
```java
class Person(firstName: String) {
}
```
主构造函数不能包含热河代码。初始化代码可以被放在_init_关键字修饰的**初始块中**：
```java
class Customer(name: String) {
    init {
        logger.info("Customer initialized with value ${name}")
    }
}
```
注意：主构造函数中的参数可以在初始块中使用。他们也可以在类体声明的property initializers（属性初始化）中使用：？
```java
class Customer(name: String) {
    val customerKey = name.toUpperCase()
}
```
实际上，对于在主构造函数声明属性和初始化他们，Kotlin有个简洁的语法：
```java
class Person(val firstName: String, val lastName: String, var age: Int) {
  // ...
}
和常规属性相同，声明在主构造函数中的属性既可以是可变的（_var_）也可以是只读的（_val_）。



如果构造函数有注释或者可见修饰符，_constructor_关键字不可省略，修饰符在前面：
```java
class Customer public @Inject constructor(name: String) { ... }
```
