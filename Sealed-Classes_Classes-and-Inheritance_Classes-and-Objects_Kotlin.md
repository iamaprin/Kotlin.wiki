### Sealed Classes
封闭类（sealed classes）被用来取代限制类层次结构（restricted class hierarchies），即一个值只拥有一个有限的类型，不能有其他类型。他们在某种意义上是枚举类的延伸：枚举类型值的集合仍然是受限制的，但是每个枚举常量只作为单一实例的形式存在，尽管封闭类的子类可以拥有包含状态的多实例。  
  
在类名前添加_sealed_修饰符来声明封闭类。封闭类可以有子类，但是他们必须嵌套在封闭类本身的声明中（？）：
```java
sealed class Expr {
    class Const(val number: Double) : Expr()
    class Sum(val e1: Expr, val e2: Expr) : Expr()
    object NotANumber : Expr()
}
```
注意，封闭类的拓展子类（间接继承者）可以被放在任何地方，不一定在封闭类的声明中。  
  
当你在**when**表达式中使用他们，那么用封闭类的关键优点就显现出来。如果有能验证声明涵盖了所有情况的可能，你将不需要为这个声明添加一个_else从句_。
```java
fun eval(expr: Expr): Double = when(expr) {
    is Const -> expr.number
    is sum -> eval(expr.e1) + eval(expr.e2)
    NotANumber -> Double.NaN
    //因为我们已经涵盖了所有情况，所以我们不再需要else从句。
}
