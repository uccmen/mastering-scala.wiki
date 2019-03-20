## Type Hierarchy
![Scala Type Hierarchy](https://docs.scala-lang.org/resources/images/tour/unified-types-diagram.svg)

## Type Casting
Value types can only be cast in the following way
![Type casting](https://docs.scala-lang.org/resources/images/tour/type-casting-diagram.svg)

Casting is unidirectional.
Below will not compile
```scala
val x: Long = 987654321
val y: Float = x  // 9.8765434E8
val z: Long = y  // Does not conform
```

## Nothing & Null
`Nothing`
- Common use to signal non-termination e.g. thrown exception, program exit, or an infinite loop.
- does not evaluate to a value

`Null`
- has value `null`.
- advised to never use in Scala code.