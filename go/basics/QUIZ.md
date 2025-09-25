# Go Basics Quiz

Test your understanding of Go fundamentals! Try to answer these questions before checking the answers at the bottom.

## Section 1: Variables and Data Types

**Question 1:** What will be the output of this code?
```go
var x int
var y = 10
z := 20
fmt.Printf("%d %d %d", x, y, z)
```
a) `0 10 20`  
b) `nil 10 20`  
c) Compilation error  
d) `undefined 10 20`

**Question 2:** Which variable declaration is INVALID?
a) `var name string = "Alice"`  
b) `age := 25`  
c) `var height, weight float64`  
d) `const := 42`

**Question 3:** What's the zero value of a boolean in Go?
a) `nil`  
b) `0`  
c) `false`  
d) `""`

## Section 2: Control Structures

**Question 4:** What will this code print?
```go
for i := 0; i < 3; i++ {
    if i == 1 {
        continue
    }
    fmt.Print(i)
}
```
a) `012`  
b) `02`  
c) `01`  
d) `12`

**Question 5:** What's the output of this switch statement?
```go
x := 2
switch x {
case 1:
    fmt.Print("one")
case 2:
    fmt.Print("two")
    fallthrough
case 3:
    fmt.Print("three")
}
```
a) `two`  
b) `twothree`  
c) `three`  
d) Compilation error

## Section 3: Functions

**Question 6:** What will this function return?
```go
func mystery() (x int) {
    x = 5
    return
}
```
a) `0`  
b) `5`  
c) Compilation error  
d) `nil`

**Question 7:** What's the output?
```go
func modify(slice []int) {
    slice[0] = 100
}

func main() {
    s := []int{1, 2, 3}
    modify(s)
    fmt.Print(s[0])
}
```
a) `1`  
b) `100`  
c) `0`  
d) Compilation error

## Section 4: Arrays and Slices

**Question 8:** What will `len(s)` and `cap(s)` be?
```go
s := make([]int, 3, 10)
```
a) `len=3, cap=3`  
b) `len=10, cap=10`  
c) `len=3, cap=10`  
d) `len=0, cap=10`

**Question 9:** What happens with this slice operation?
```go
s := []int{1, 2, 3, 4, 5}
s2 := s[1:4]
s2[0] = 100
fmt.Print(s[1])
```
a) `2`  
b) `100`  
c) `1`  
d) Compilation error

**Question 10:** What will be the result?
```go
arr := [3]int{1, 2, 3}
slice := arr[:]
slice = append(slice, 4)
fmt.Printf("%d %d", len(arr), len(slice))
```
a) `3 3`  
b) `4 4`  
c) `3 4`  
d) `4 3`

## Section 5: Maps

**Question 11:** What will this print?
```go
m := map[string]int{"a": 1, "b": 2}
value, ok := m["c"]
fmt.Printf("%d %t", value, ok)
```
a) `0 false`  
b) `nil false`  
c) Compilation error  
d) `0 true`

**Question 12:** What happens when you delete a non-existent key?
```go
m := map[string]int{"a": 1}
delete(m, "b")
fmt.Print(len(m))
```
a) Panic  
b) `0`  
c) `1`  
d) Compilation error

## Section 6: Structs

**Question 13:** What will this print?
```go
type Person struct {
    Name string
    Age  int
}

func (p Person) Birthday() {
    p.Age++
}

func main() {
    person := Person{"Alice", 25}
    person.Birthday()
    fmt.Print(person.Age)
}
```
a) `25`  
b) `26`  
c) `0`  
d) Compilation error

**Question 14:** What's the output?
```go
type Employee struct {
    Person
    ID int
}

type Person struct {
    Name string
}

func main() {
    emp := Employee{Person{"Alice"}, 123}
    fmt.Print(emp.Name)
}
```
a) `Alice`  
b) Compilation error  
c) `""`  
d) `Person.Name`

## Section 7: Interfaces

**Question 15:** Which statement is true about interfaces in Go?
a) Interfaces must be explicitly implemented  
b) Interfaces are implemented implicitly  
c) A type can implement only one interface  
d) Interfaces can contain fields

**Question 16:** What will this print?
```go
var i interface{} = 42
if v, ok := i.(string); ok {
    fmt.Print("string: " + v)
} else {
    fmt.Print("not string")
}
```
a) `string: 42`  
b) `not string`  
c) `string: `  
d) Compilation error

## Section 8: Goroutines and Channels

**Question 17:** What's the problem with this code?
```go
func main() {
    go fmt.Println("Hello from goroutine")
    fmt.Println("Hello from main")
}
```
a) Compilation error  
b) The goroutine might not execute  
c) It will panic  
d) Nothing wrong

**Question 18:** What will happen?
```go
ch := make(chan int)
ch <- 42
fmt.Print(<-ch)
```
a) Prints `42`  
b) Deadlock  
c) Compilation error  
d) Prints `0`

**Question 19:** What's the capacity of this channel?
```go
ch := make(chan int, 5)
```
a) `0`  
b) `5`  
c) Unlimited  
d) `1`

## Section 9: Error Handling

**Question 20:** What's the conventional way to handle errors in Go?
```go
result, err := someFunction()
// What should go here?
```
a) `if err { ... }`  
b) `if err != nil { ... }`  
c) `try { ... } catch(err) { ... }`  
d) `if err == true { ... }`

**Question 21:** What will this print?
```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

func main() {
    result, err := divide(10, 0)
    fmt.Printf("%d %v", result, err != nil)
}
```
a) `0 true`  
b) `0 false`  
c) Panic  
d) `10 true`

## Coding Challenges

**Challenge 1:** Write a function that takes a slice of integers and returns the sum of all even numbers.

**Challenge 2:** Create a struct `Rectangle` with methods to calculate area and perimeter. Implement a `Shape` interface.

**Challenge 3:** Write a program that uses goroutines to calculate the sum of numbers from 1 to 1000000, splitting the work among multiple goroutines.

**Challenge 4:** Implement a simple cache using a map with mutex for thread safety.

---

## Answers

### Section 1: Variables and Data Types
1. **a) `0 10 20`** - Zero value of int is 0
2. **d) `const := 42`** - `const` is a reserved keyword
3. **c) `false`** - Zero value of bool is false

### Section 2: Control Structures
4. **b) `02`** - `continue` skips iteration when i=1
5. **b) `twothree`** - `fallthrough` continues to next case

### Section 3: Functions
6. **b) `5`** - Named return value, naked return returns x=5
7. **b) `100`** - Slices are reference types, modification affects original

### Section 4: Arrays and Slices
8. **c) `len=3, cap=10`** - make([]int, length, capacity)
9. **b) `100`** - Slices share underlying array
10. **c) `3 4`** - Array length unchanged, slice grows

### Section 5: Maps
11. **a) `0 false`** - Zero value and false for missing key
12. **c) `1`** - delete() on non-existent key is safe, no-op

### Section 6: Structs
13. **a) `25`** - Value receiver, original struct unchanged
14. **a) `Alice`** - Embedded struct fields are promoted

### Section 7: Interfaces
15. **b) Interfaces are implemented implicitly** - No explicit declaration needed
16. **b) `not string`** - Type assertion fails, 42 is int not string

### Section 8: Goroutines and Channels
17. **b) The goroutine might not execute** - Main might exit before goroutine runs
18. **b) Deadlock** - Unbuffered channel blocks on send with no receiver
19. **b) `5`** - Buffered channel with capacity 5

### Section 9: Error Handling
20. **b) `if err != nil { ... }`** - Standard Go error checking idiom
21. **a) `0 true`** - Returns zero value and error is not nil

### Coding Challenge Solutions

**Challenge 1:**
```go
func sumEvens(numbers []int) int {
    sum := 0
    for _, num := range numbers {
        if num%2 == 0 {
            sum += num
        }
    }
    return sum
}
```

**Challenge 2:**
```go
type Shape interface {
    Area() float64
    Perimeter() float64
}

type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}
```

**Challenge 3:**
```go
package main

import (
    "fmt"
    "sync"
)

func sumRange(start, end int, result chan<- int) {
    sum := 0
    for i := start; i <= end; i++ {
        sum += i
    }
    result <- sum
}

func main() {
    const numGoroutines = 4
    const total = 1000000
    chunkSize := total / numGoroutines
    
    results := make(chan int, numGoroutines)
    
    for i := 0; i < numGoroutines; i++ {
        start := i*chunkSize + 1
        end := (i + 1) * chunkSize
        if i == numGoroutines-1 {
            end = total // Handle remainder
        }
        go sumRange(start, end, results)
    }
    
    totalSum := 0
    for i := 0; i < numGoroutines; i++ {
        totalSum += <-results
    }
    
    fmt.Printf("Sum of 1 to %d: %d\n", total, totalSum)
}
```

**Challenge 4:**
```go
package main

import (
    "fmt"
    "sync"
)

type Cache struct {
    mu   sync.RWMutex
    data map[string]interface{}
}

func NewCache() *Cache {
    return &Cache{
        data: make(map[string]interface{}),
    }
}

func (c *Cache) Set(key string, value interface{}) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.data[key] = value
}

func (c *Cache) Get(key string) (interface{}, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    value, exists := c.data[key]
    return value, exists
}

func (c *Cache) Delete(key string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    delete(c.data, key)
}

func main() {
    cache := NewCache()
    
    cache.Set("user:1", "Alice")
    cache.Set("user:2", "Bob")
    
    if value, exists := cache.Get("user:1"); exists {
        fmt.Printf("Found: %v\n", value)
    }
    
    cache.Delete("user:1")
    
    if _, exists := cache.Get("user:1"); !exists {
        fmt.Println("user:1 not found after deletion")
    }
}
```

## Scoring
- **18-21 correct:** Excellent! You have a strong grasp of Go basics
- **14-17 correct:** Good! Review the topics you missed
- **10-13 correct:** Fair. Spend more time with the concepts you struggled with
- **Below 10:** Keep practicing! Review the README and try the exercises

Ready for more challenges? Check out the exercises in the `../exercises/` directory!