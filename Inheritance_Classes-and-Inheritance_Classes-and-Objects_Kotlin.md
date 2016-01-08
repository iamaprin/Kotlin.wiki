### 继承
Kotlin中所有的类有个公共父类_Any_，对于没有超类声明的类它是默认父类：
```java
class Example // Implicitly inherits from any
```
_Any_不是_java.lang.Object_；特别的是，它除了_equals()_，_hashcode()_和_toString()_以外没有其他的成员。有关更多细节，请查阅[Java interoperability？](127.0.0.1)  
要声明一个显式超类，我们将父类放在类头的冒号后面：
```java
open class Base(p: Int)
class Derived(p: Int) : Base(p)
```
如果类有主构造函数，基类可以（和必须）使用主构造函数的参数被正确的初始化。  
如果类没有主构造函数，那么每个次构造函数必须使用_super_关键字初始化基类，或者将其委托给如上的其他构造函数。注意在这种情况下，不同的次构造函数调用基类不同的构造函数：
```java
class MyView : View {
    constructor(ctx: Context) : super(ctx) {
    }

    constructor(ctx: Context, attrs: AttributeSet) : super(ctx, attrs) {
    }
}
```
类中的_open_注释和java的_final_的作用相反：它允许其他类继承此类。默认情况下，Kotlin中的类是final，根据Effective Java，Item 17：要么为继承专门设计，并给出文档，要不然就禁止它。  
**重写成员**  
如我们之前提到的一样，在Kotlin中我们坚持使事情变得明确。和Java不一样，对于可重写成员（我们称它_open_）和重写本身，Kotlin要求明确的注释：
```java
open class Base {
    open fun v() {}
    fun nv() {}
}
class Derived() : Base() {
    override fun v() {}
}
```
