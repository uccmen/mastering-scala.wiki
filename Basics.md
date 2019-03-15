## Values
Defined with a `val` keyword.
Cannot be re-assigned.
```scala
val x = 1 + 1 // 2
x = 3 // does not compile
```

## Variables
Defined with a `var` keyword.
CAN be re-assigned.
```scala
var x = 1 + 1 // 2
x = 3
println(x) // 3
```

## Functions

An expression that takes parameters;

```scala
val multiply = (x: Int, y: Int) => x * y
```

## Methods

Similar to `Functions` but with a few key differences.
Methods are defined with a `def` keyword, followed by a name, parameter lists, return type and a body.

```scala
def multiply(x: Int, y: Int): Int = x * y
```

Methods can take multiple parameter lists
```scala
def addThenMultiply(x: Int, y: Int)(multiplier: Int): Int = (x + y) * multiplier
```

or no parameter lists at all

```scala
def name: String = System.getProperty("user.name")
```