# Syntax

## Variables

`const` declares a constant - type inferred

`var` declares a variable - type given or inferred

`var myString string` - declare as string

`var myString = "the string"` - declare as string and initialise

`var myString string = "the string"` - declare as string and initialise

`myString := "the string"` - declare as string and initialise

`myString, aString := "a", "b"` - declare as string and initialise two variables

`:=` is shorthand for declare and initialise by inferring type

`=` is assignment

`,` can be used to initialise or assign multiple at the same time

## Input

`fmt.Scan()` is used for getting user input

`var input string  //  fmt.Scan(&string)` - create a string and put user input into it

## Conditionals

Parenthesis around conditionals are optional (same for switches)

`if product > 60 { ... }`

## Scoped Short Declaration Statement

Conditionals and switches can declare a short variable declaration inside them

`if (product := x * y; product > 60) { ... }`

`switch season := "summer" ; season { ... }`

These variables are scoped to inside the conditional or switch statement

If using parenthesis, the declaration must be outside of the parenthesis

`if success := true; (success) { ... }`

## Randomness

We can use the `math/rand` package to generate random numbers

`randomNumber := rand.Intn(100)`

As we’re just running our code each time, we need to seed the rand function

`rand.Seed(time.Now().UnixNano())`

## Functions

### Function Declaration

Functions are declared using the keyword `func`

`func myFunction() { ... }`

### Parameter Types

Function parameters must declare their types

`function myFunction(p1 string, p2 int) { ... }`

Same type parameters can be declared once, similar to declaration

`function myOtherFunction(v1, v2 string) { ... }`

### Return Types

Function definitions can declare their return types, similar to PHP and TS

`function myFunction() string { ... }` declares it will return a string

Functions can also return multiple values

```go
function myFunction() (string, float32) {
  return "test", 32.2
}
```

## Defer Function Calls

Use keyword `defer` to defer a function call until the end of the current scope. This can be useful for logging, file writing and other utilities. Can be useful when you have multiple return statements to return early, but want to call the same functionality no matter where you return.

## Addresses and Pointers

### **Addresses**

You can get the address in memory for a variable using `&`

```go
myString := "string"
fmt.Println(&myString) // 0xc000018038
```

### **Pointers**

You can create variables that store addresses, which are called pointers

```go
myString := “string”
var myPointer *string = &myString
fmt.Println(myPointer) // 0xc000018038
```

Functions can take pointers as parameters or return them. Their types are declared using an asterisk as a prefix

`func myFunc(myPointer *int) *int { ... }`

### **Dereferencing (or indirecting)**

Pointers can be dereferenced to read or set the actual value stored at the address. Naturally this affects the original variable that is stored at this address.

```go
lyrics := "Moments so dear" 
pointerForStr := &lyrics
fmt.Println(*pointerForStr) // Moments so dear

*pointerForStr = "Journeys to plan" 
fmt.Println(lyrics) // Journeys to plan
```