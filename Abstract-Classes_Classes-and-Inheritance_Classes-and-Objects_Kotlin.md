### 抽象类
类和它的一些成员可以被声明为_abstract_。一个抽象成员在本类中不能有实现。注意我们不需要用open注释一个抽象类或者一个方法——因为这是不言而喻的。  
我们可以用抽象成员重写非抽象open成员：
```java
open class Base {
    open fun f() {}
}

abstract class Derived : Base() {
    override abstract fun f()
    //aprinim
}
```
