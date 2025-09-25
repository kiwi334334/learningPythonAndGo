# Go Basics

## Table of Contents
1. [Getting Started](#getting-started)
2. [Variables and Data Types](#variables-and-data-types)
3. [Control Structures](#control-structures)
4. [Functions](#functions)
5. [Arrays and Slices](#arrays-and-slices)
6. [Maps](#maps)
7. [Structs](#structs)
8. [Interfaces](#interfaces)
9. [Goroutines and Channels](#goroutines-and-channels)
10. [Error Handling](#error-handling)
11. [Packages and Modules](#packages-and-modules)

## Getting Started

Every Go program starts with a package declaration and imports.

```go
package main

import (
    "fmt"
    "math"
    "strings"
)

func main() {
    fmt.Println("Hello, World!")
}
```

### Running Go Programs
```bash
# Run directly
go run main.go

# Build and run
go build main.go
./main

# Initialize a module
go mod init myproject
```

## Variables and Data Types

Go is statically typed with type inference capabilities.

```go
package main

import "fmt"

func main() {
    // Variable declarations
    var name string = "Alice"
    var age int = 25
    var height float64 = 5.6
    var isStudent bool = true
    
    // Short variable declaration (type inference)
    city := "New York"
    temperature := 72.5
    
    // Multiple variable declaration
    var (
        firstName = "John"
        lastName  = "Doe"
        score     = 95
    )
    
    // Zero values
    var defaultInt int       // 0
    var defaultString string // ""
    var defaultBool bool     // false
    
    fmt.Printf("Name: %s, Age: %d, Height: %.1f\n", name, age, height)
    fmt.Printf("Type of city: %T\n", city)
}
```

### Basic Data Types
```go
// Integers
var i8 int8 = 127
var i16 int16 = 32767
var i32 int32 = 2147483647
var i64 int64 = 9223372036854775807
var ui uint = 42

// Floating point
var f32 float32 = 3.14
var f64 float64 = 3.141592653589793

// Complex numbers
var c64 complex64 = 1 + 2i
var c128 complex128 = 2 + 3i

// Strings and runes
var str string = "Hello, 世界"
var r rune = '世' // rune is an alias for int32

// Type conversion
var x int = 42
var y float64 = float64(x)
var z uint = uint(y)
```

## Control Structures

### Conditional Statements
```go
package main

import "fmt"

func main() {
    score := 85
    
    // Basic if-else
    if score >= 90 {
        fmt.Println("Grade: A")
    } else if score >= 80 {
        fmt.Println("Grade: B")
    } else if score >= 70 {
        fmt.Println("Grade: C")
    } else {
        fmt.Println("Grade: F")
    }
    
    // If with initialization
    if grade := calculateGrade(score); grade == "A" {
        fmt.Println("Excellent work!")
    }
    
    // Switch statement
    day := "Monday"
    switch day {
    case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday":
        fmt.Println("Weekday")
    case "Saturday", "Sunday":
        fmt.Println("Weekend")
    default:
        fmt.Println("Invalid day")
    }
    
    // Switch without expression (like if-else chain)
    switch {
    case score >= 90:
        fmt.Println("Excellent")
    case score >= 70:
        fmt.Println("Good")
    default:
        fmt.Println("Needs improvement")
    }
}

func calculateGrade(score int) string {
    if score >= 90 {
        return "A"
    }
    return "B"
}
```

### Loops
```go
package main

import "fmt"

func main() {
    // Basic for loop
    for i := 0; i < 5; i++ {
        fmt.Printf("Count: %d\n", i)
    }
    
    // While-style loop
    count := 0
    for count < 3 {
        fmt.Printf("While count: %d\n", count)
        count++
    }
    
    // Infinite loop (use with break)
    counter := 0
    for {
        if counter >= 3 {
            break
        }
        fmt.Printf("Infinite loop: %d\n", counter)
        counter++
    }
    
    // Range over slice
    fruits := []string{"apple", "banana", "orange"}
    for index, fruit := range fruits {
        fmt.Printf("%d: %s\n", index, fruit)
    }
    
    // Range over map
    ages := map[string]int{"Alice": 25, "Bob": 30}
    for name, age := range ages {
        fmt.Printf("%s is %d years old\n", name, age)
    }
    
    // Skip index or value with _
    for _, fruit := range fruits {
        fmt.Println(fruit)
    }
}
```

## Functions

```go
package main

import (
    "fmt"
    "errors"
)

// Basic function
func greet(name string) string {
    return fmt.Sprintf("Hello, %s!", name)
}

// Function with multiple parameters
func add(a, b int) int {
    return a + b
}

// Function with multiple return values
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// Named return values
func calculate(a, b int) (sum, product int) {
    sum = a + b
    product = a * b
    return // naked return
}

// Variadic function
func sum(numbers ...int) int {
    total := 0
    for _, num := range numbers {
        total += num
    }
    return total
}

// Function as a type
type MathOperation func(int, int) int

func applyOperation(a, b int, op MathOperation) int {
    return op(a, b)
}

// Anonymous function and closures
func main() {
    // Basic function calls
    message := greet("Alice")
    fmt.Println(message)
    
    result := add(5, 3)
    fmt.Printf("5 + 3 = %d\n", result)
    
    // Multiple return values
    quotient, err := divide(10, 3)
    if err != nil {
        fmt.Printf("Error: %v\n", err)
    } else {
        fmt.Printf("10 / 3 = %.2f\n", quotient)
    }
    
    // Named returns
    s, p := calculate(4, 5)
    fmt.Printf("Sum: %d, Product: %d\n", s, p)
    
    // Variadic function
    total := sum(1, 2, 3, 4, 5)
    fmt.Printf("Sum: %d\n", total)
    
    // Function as parameter
    multiply := func(a, b int) int { return a * b }
    result = applyOperation(6, 7, multiply)
    fmt.Printf("6 * 7 = %d\n", result)
    
    // Closure
    counter := makeCounter()
    fmt.Println(counter()) // 1
    fmt.Println(counter()) // 2
    fmt.Println(counter()) // 3
}

func makeCounter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}
```

## Arrays and Slices

```go
package main

import "fmt"

func main() {
    // Arrays (fixed size)
    var arr1 [5]int                    // [0 0 0 0 0]
    arr2 := [5]int{1, 2, 3, 4, 5}     // [1 2 3 4 5]
    arr3 := [...]int{1, 2, 3}         // [1 2 3] (size inferred)
    
    fmt.Printf("Array: %v, Length: %d\n", arr2, len(arr2))
    
    // Slices (dynamic arrays)
    var slice1 []int                   // nil slice
    slice2 := []int{1, 2, 3, 4, 5}    // slice literal
    slice3 := make([]int, 5)          // make with length 5
    slice4 := make([]int, 3, 10)      // length 3, capacity 10
    
    fmt.Printf("Slice: %v, Length: %d, Capacity: %d\n", 
               slice2, len(slice2), cap(slice2))
    
    // Slice operations
    slice2 = append(slice2, 6, 7)     // append elements
    fmt.Printf("After append: %v\n", slice2)
    
    // Slicing
    subSlice := slice2[1:4]           // elements 1, 2, 3 (indices 1-3)
    fmt.Printf("Sub-slice [1:4]: %v\n", subSlice)
    
    // Copy slices
    copied := make([]int, len(slice2))
    copy(copied, slice2)
    fmt.Printf("Copied slice: %v\n", copied)
    
    // 2D slice
    matrix := [][]int{
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9},
    }
    fmt.Printf("Matrix: %v\n", matrix)
    
    // Iterating over slices
    for i, value := range slice2 {
        fmt.Printf("Index %d: %d\n", i, value)
    }
}
```

## Maps

```go
package main

import "fmt"

func main() {
    // Map declaration and initialization
    var ages map[string]int
    ages = make(map[string]int)
    
    // Map literal
    scores := map[string]int{
        "Alice": 95,
        "Bob":   87,
        "Carol": 92,
    }
    
    // Adding/updating values
    ages["Alice"] = 25
    ages["Bob"] = 30
    scores["David"] = 88
    
    fmt.Printf("Scores: %v\n", scores)
    
    // Accessing values
    aliceScore := scores["Alice"]
    fmt.Printf("Alice's score: %d\n", aliceScore)
    
    // Check if key exists
    score, exists := scores["Eve"]
    if exists {
        fmt.Printf("Eve's score: %d\n", score)
    } else {
        fmt.Println("Eve not found")
    }
    
    // Delete a key
    delete(scores, "Bob")
    fmt.Printf("After deleting Bob: %v\n", scores)
    
    // Iterate over map
    for name, score := range scores {
        fmt.Printf("%s: %d\n", name, score)
    }
    
    // Map of slices
    grades := map[string][]int{
        "Alice": {95, 87, 92},
        "Bob":   {88, 91, 85},
    }
    fmt.Printf("Alice's grades: %v\n", grades["Alice"])
}
```

## Structs

```go
package main

import "fmt"

// Define a struct
type Person struct {
    Name    string
    Age     int
    Email   string
    Address Address
}

type Address struct {
    Street string
    City   string
    State  string
}

// Method with receiver
func (p Person) Greet() string {
    return fmt.Sprintf("Hello, I'm %s", p.Name)
}

// Method with pointer receiver (can modify the struct)
func (p *Person) HaveBirthday() {
    p.Age++
}

// Method with pointer receiver
func (p *Person) UpdateEmail(newEmail string) {
    p.Email = newEmail
}

func main() {
    // Struct initialization
    var person1 Person
    person1.Name = "Alice"
    person1.Age = 25
    
    // Struct literal
    person2 := Person{
        Name:  "Bob",
        Age:   30,
        Email: "bob@example.com",
        Address: Address{
            Street: "123 Main St",
            City:   "New York",
            State:  "NY",
        },
    }
    
    // Short initialization
    person3 := Person{"Carol", 28, "carol@example.com", Address{}}
    
    fmt.Printf("Person 1: %+v\n", person1)
    fmt.Printf("Person 2: %+v\n", person2)
    
    // Calling methods
    greeting := person2.Greet()
    fmt.Println(greeting)
    
    // Modify using pointer receiver
    person2.HaveBirthday()
    fmt.Printf("After birthday: %+v\n", person2)
    
    // Anonymous struct
    config := struct {
        Host string
        Port int
    }{
        Host: "localhost",
        Port: 8080,
    }
    fmt.Printf("Config: %+v\n", config)
    
    // Struct embedding (composition)
    type Employee struct {
        Person
        ID       int
        Position string
    }
    
    emp := Employee{
        Person: Person{
            Name: "David",
            Age:  35,
        },
        ID:       1001,
        Position: "Developer",
    }
    
    // Can access embedded fields directly
    fmt.Printf("Employee name: %s\n", emp.Name)
    fmt.Printf("Employee greeting: %s\n", emp.Greet())
}
```

## Interfaces

```go
package main

import (
    "fmt"
    "math"
)

// Define interfaces
type Shape interface {
    Area() float64
    Perimeter() float64
}

type Describer interface {
    Describe() string
}

// Implement interfaces with different types
type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

func (r Rectangle) Describe() string {
    return fmt.Sprintf("Rectangle with width %.2f and height %.2f", r.Width, r.Height)
}

type Circle struct {
    Radius float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

func (c Circle) Perimeter() float64 {
    return 2 * math.Pi * c.Radius
}

func (c Circle) Describe() string {
    return fmt.Sprintf("Circle with radius %.2f", c.Radius)
}

// Function that accepts interface
func printShapeInfo(s Shape) {
    fmt.Printf("Area: %.2f, Perimeter: %.2f\n", s.Area(), s.Perimeter())
}

// Type assertion and type switch
func processShape(s interface{}) {
    // Type assertion
    if shape, ok := s.(Shape); ok {
        fmt.Printf("This is a shape with area: %.2f\n", shape.Area())
    }
    
    // Type switch
    switch v := s.(type) {
    case Rectangle:
        fmt.Printf("Rectangle: %+v\n", v)
    case Circle:
        fmt.Printf("Circle: %+v\n", v)
    case string:
        fmt.Printf("String: %s\n", v)
    default:
        fmt.Printf("Unknown type: %T\n", v)
    }
}

func main() {
    rect := Rectangle{Width: 10, Height: 5}
    circle := Circle{Radius: 7}
    
    // Interface variables
    var shape Shape
    
    shape = rect
    printShapeInfo(shape)
    
    shape = circle
    printShapeInfo(shape)
    
    // Slice of interfaces
    shapes := []Shape{rect, circle}
    for _, s := range shapes {
        printShapeInfo(s)
        if desc, ok := s.(Describer); ok {
            fmt.Println(desc.Describe())
        }
    }
    
    // Empty interface (interface{})
    var anything interface{}
    anything = 42
    fmt.Printf("Value: %v, Type: %T\n", anything, anything)
    
    anything = "Hello"
    fmt.Printf("Value: %v, Type: %T\n", anything, anything)
    
    // Type assertions and switches
    processShape(rect)
    processShape(circle)
    processShape("not a shape")
}
```

## Goroutines and Channels

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

// Basic goroutine
func sayHello(name string) {
    for i := 0; i < 3; i++ {
        fmt.Printf("Hello %s! (%d)\n", name, i)
        time.Sleep(100 * time.Millisecond)
    }
}

// Worker function for channels
func worker(id int, jobs <-chan int, results chan<- int) {
    for job := range jobs {
        fmt.Printf("Worker %d processing job %d\n", id, job)
        time.Sleep(time.Second)
        results <- job * 2
    }
}

func main() {
    // Basic goroutines
    fmt.Println("Starting goroutines...")
    go sayHello("Alice")
    go sayHello("Bob")
    
    // Wait a bit to see goroutines execute
    time.Sleep(500 * time.Millisecond)
    
    // Channels
    fmt.Println("\n--- Channels ---")
    
    // Unbuffered channel
    messages := make(chan string)
    
    go func() {
        messages <- "Hello from goroutine!"
    }()
    
    msg := <-messages
    fmt.Println(msg)
    
    // Buffered channel
    numbers := make(chan int, 3)
    numbers <- 1
    numbers <- 2
    numbers <- 3
    
    fmt.Println(<-numbers)
    fmt.Println(<-numbers)
    fmt.Println(<-numbers)
    
    // Channel directions (send-only, receive-only)
    pings := make(chan string, 1)
    pongs := make(chan string, 1)
    
    ping(pings, "Hello")
    pong(pings, pongs)
    fmt.Println(<-pongs)
    
    // Select statement
    fmt.Println("\n--- Select ---")
    c1 := make(chan string)
    c2 := make(chan string)
    
    go func() {
        time.Sleep(1 * time.Second)
        c1 <- "one"
    }()
    
    go func() {
        time.Sleep(2 * time.Second)
        c2 <- "two"
    }()
    
    for i := 0; i < 2; i++ {
        select {
        case msg1 := <-c1:
            fmt.Println("Received", msg1)
        case msg2 := <-c2:
            fmt.Println("Received", msg2)
        case <-time.After(3 * time.Second):
            fmt.Println("Timeout")
        }
    }
    
    // Worker pool pattern
    fmt.Println("\n--- Worker Pool ---")
    jobs := make(chan int, 100)
    results := make(chan int, 100)
    
    // Start workers
    for w := 1; w <= 3; w++ {
        go worker(w, jobs, results)
    }
    
    // Send jobs
    for j := 1; j <= 5; j++ {
        jobs <- j
    }
    close(jobs)
    
    // Collect results
    for r := 1; r <= 5; r++ {
        <-results
    }
    
    // WaitGroup example
    fmt.Println("\n--- WaitGroup ---")
    var wg sync.WaitGroup
    
    for i := 1; i <= 3; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            fmt.Printf("Goroutine %d starting\n", id)
            time.Sleep(time.Second)
            fmt.Printf("Goroutine %d done\n", id)
        }(i)
    }
    
    wg.Wait()
    fmt.Println("All goroutines completed")
}

func ping(pings chan<- string, msg string) {
    pings <- msg
}

func pong(pings <-chan string, pongs chan<- string) {
    msg := <-pings
    pongs <- msg
}
```

## Error Handling

```go
package main

import (
    "errors"
    "fmt"
    "strconv"
)

// Custom error type
type ValidationError struct {
    Field   string
    Message string
}

func (e ValidationError) Error() string {
    return fmt.Sprintf("validation error in field '%s': %s", e.Field, e.Message)
}

// Function that returns an error
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// Function with custom error
func validateAge(age int) error {
    if age < 0 {
        return ValidationError{
            Field:   "age",
            Message: "cannot be negative",
        }
    }
    if age > 150 {
        return ValidationError{
            Field:   "age",
            Message: "seems unrealistic",
        }
    }
    return nil
}

// Multiple return values with error
func parseAndValidate(s string) (int, error) {
    num, err := strconv.Atoi(s)
    if err != nil {
        return 0, fmt.Errorf("failed to parse '%s': %w", s, err)
    }
    
    if err := validateAge(num); err != nil {
        return 0, err
    }
    
    return num, nil
}

func main() {
    // Basic error handling
    result, err := divide(10, 2)
    if err != nil {
        fmt.Printf("Error: %v\n", err)
    } else {
        fmt.Printf("Result: %.2f\n", result)
    }
    
    // Error with zero division
    _, err = divide(10, 0)
    if err != nil {
        fmt.Printf("Error: %v\n", err)
    }
    
    // Custom error handling
    err = validateAge(-5)
    if err != nil {
        fmt.Printf("Validation error: %v\n", err)
        
        // Type assertion for custom error
        if validationErr, ok := err.(ValidationError); ok {
            fmt.Printf("Field: %s, Message: %s\n", validationErr.Field, validationErr.Message)
        }
    }
    
    // Error wrapping and unwrapping
    age, err := parseAndValidate("abc")
    if err != nil {
        fmt.Printf("Parse error: %v\n", err)
        
        // Check if error is of specific type
        var validationErr ValidationError
        if errors.As(err, &validationErr) {
            fmt.Println("This is a validation error")
        }
        
        // Check if error wraps another error
        if errors.Is(err, strconv.ErrSyntax) {
            fmt.Println("This wraps a syntax error")
        }
    } else {
        fmt.Printf("Valid age: %d\n", age)
    }
    
    // Panic and recover
    fmt.Println("\n--- Panic and Recover ---")
    defer func() {
        if r := recover(); r != nil {
            fmt.Printf("Recovered from panic: %v\n", r)
        }
    }()
    
    // This would cause a panic
    // panic("Something went wrong!")
    
    fmt.Println("Program continues...")
}
```

## Packages and Modules

### Creating a Package

**math/calculator.go**
```go
// Package declaration
package math

import "errors"

// Exported function (starts with capital letter)
func Add(a, b int) int {
    return a + b
}

// Exported function
func Subtract(a, b int) int {
    return a - b
}

// Exported function with error handling
func Divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// Unexported function (starts with lowercase letter)
func multiply(a, b int) int {
    return a * b
}

// Exported constant
const Pi = 3.14159

// Exported variable
var Version = "1.0.0"
```

**main.go**
```go
package main

import (
    "fmt"
    "myproject/math" // Import custom package
)

func main() {
    // Use exported functions
    sum := math.Add(5, 3)
    diff := math.Subtract(10, 4)
    
    quotient, err := math.Divide(15, 3)
    if err != nil {
        fmt.Printf("Error: %v\n", err)
    } else {
        fmt.Printf("15 / 3 = %.2f\n", quotient)
    }
    
    fmt.Printf("Sum: %d, Difference: %d\n", sum, diff)
    fmt.Printf("Pi: %.5f, Version: %s\n", math.Pi, math.Version)
    
    // This would cause a compile error (unexported):
    // result := math.multiply(2, 3)
}
```

### Module Management

```bash
# Initialize a new module
go mod init myproject

# Add dependencies
go get github.com/gorilla/mux

# Update dependencies
go mod tidy

# View module dependencies
go list -m all
```

**go.mod example**
```
module myproject

go 1.21

require (
    github.com/gorilla/mux v1.8.0
)
```

## Next Steps

After mastering these basics, explore:
- **Advanced Concurrency**: Context, sync package, atomic operations
- **Testing**: Unit tests, benchmarks, table-driven tests
- **Web Development**: HTTP servers, REST APIs, middleware
- **Database Integration**: SQL drivers, ORMs
- **Popular Libraries**: Gin, Echo, GORM, Cobra
- **Build Tools**: Cross-compilation, build tags, vendoring

Practice these concepts by working through the exercises in the `../exercises/` directory!