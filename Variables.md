To create variables, there is a lot of indentifiers:

- *const*: this will be a constant
- *point*: this will point to a memory address (a pointer) OR used to declare arrays
- *keep*: this variable will be kept during the `delete` or `delete_end`
- *?*: this is a suffix, it makes the variable undefined
- *struct*: allows to use `data` data type

Types:

- *data*: it is just a struct, to define a variable with it, it is `<data-name> struct <var-name>`
- *int*: just an int
- *char*: just a char

here is a few examples:

1: if I would want an int, named `x`, that has a value of 5
```
int x = 5
```
2: if I would want a variable named `y` that points to the memory address of `x`
```
point int y = ref x
```
3: if I want an array of size of 3, of integers, named `x` that has those values : [1, 2, 3]
```
point int x = malloc(sizeof(int) * 3)
x[0] = 1
x[1] = 2
x[2] = 3
```
4: if I want a string, named `x`, with the value of `"Hello, World!"` (C way)
```
point char x = "Hello, World!"
```
5: if I want a string, named `x`, with the value of `"Hello, World!"` (Calcium way, better when wanting dynamic strings)
```
# Header
import "string.ca"

# [...] in a function
string struct x = string.create("Hello, World!")
```