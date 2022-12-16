#### Strings

Text wrapped by quotes is treated as string, f.e. `"THIS IS STRING"`

#### Numbers

L operates on double-precision numbers, there are no "integers" per se.

Every number will be, well, a number, f.e. `1`, `42` or `3.14`.

#### Variables

Variables holds some values, to be later user or modified.
Variables looks like this:
```
var identifier = value
```

You can hold everything in variables - strings, numbers, functions (more on functions later) and class instances (more on classes later).

Sometimes you don't want to modify your variables - don't worry, we have vals as well
```
val identifier = value
```

Examples:

```
var text = "test"
var number = 12.34
val youCantChangeMe = ";_;"
```

#### Functions

Functions are defined like so:
```
fun functionName(arguments) {
  return expression
}
```

You can omit return keyword, then function won't return a value.

Exemplary functions:
```
fun add(a, b) {
  return a + b
}

fun doSomethingFun(text) {
  print(text)
}
```

You can pass functions to other functions as well:

```
fun executeFunction(f) {
  return f(1)
}

fun returnNumberPlusOne(number) {
  return number + 1
}

print(executeFunction(returnNumberPlusOne))
```

#### Classes

```
class Test {
  init(a, b) {
    this.a = a
    this.b = b
  }

  fun add() {
    return this.a + this.b
  }
}

val test = Test(1,2)
print(test.add())
```



