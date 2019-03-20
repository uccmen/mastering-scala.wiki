## Classes
- Can contain methods, values, variables, types, objects, traits, and classes which are collectively called **members**
```scala
class Point(var x: Int, var y: Int) {

  def move(dx: Int, dy: Int): Unit = {
    x = x + dx
    y = y + dy
  }

  override def toString: String =
    s"($x, $y)"
}
```

The class Point has 4 `members`:
- the vars `x` and `y`
- the method `move`
- the overridden method `toString`

## Constructors
The constructor in the above example are `var x` and `var y`.

Constructors can have optional parameters by providing a default value
```scala
class Point(var x: Int = 0, var y: Int = 0)

val origin = new Point  // x and y are both set to 0
val point1 = new Point(1)
println(point1.x)  // prints 1
```

Since constructors reads arguments left to right,
if you just wanted to pass in a y value, 
you would need to name the parameter. This also improves readability and code clarity.
```scala
class Point(var x: Int = 0, var y: Int = 0)
val point2 = new Point(y=2)
println(point2.y)  // prints 2
```                   

## Private Members & Getter/Setter Syntax
By default, members of a class are public. 
You can use `private` modifier to hide a class member to the outside world.

```scala
class Point {
  private var _x = 0
  private var _y = 0
  private val bound = 100

  def x = _x
  def x_= (newValue: Int): Unit = {
    if (newValue < bound) _x = newValue else printWarning
  }

  def y = _y
  def y_= (newValue: Int): Unit = {
    if (newValue < bound) _y = newValue else printWarning
  }

  private def printWarning = println("WARNING: Out of bounds")
}

val point1 = new Point
point1.x = 99
point1.y = 101 // prints the warning
```

- `_x` and `_y` are private variables.
- method `x` and `y` are defined to access the private data.
- `def x_=` and `def y_=` are used to setting the value of private variables `_x` and `_y`. Notice the `_=` syntax.

Parameters without val or var are private values, visible only within the class.
```scala
class Point(x: Int, y: Int)
val point = new Point(1, 2)
point.x  // <-- does not compile
```