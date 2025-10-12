This page will show how to use the core library, it is imported automatically to every project in Calcium.

## IO handling

You can do the usage of `std.print(point char const value?)` to print a string for example you can do `std.print("Hello")`. Ok but now you want to be able to do a newline at the end of the print statement without having to write manually the \n? fear not, you can simply do the use of `std.println(point char const value?)` which does exactly as said.

So now you want to get user input, for that you can do `std.input() -> point char` to use it you can do `point char text = std.input()` Please note that there is a character cap of 256 and if exceeded, the text will be truncated to avoid memory issues

Now you want to use files huh? Well we got it covered for you. To read file we made a quite simple way to do it, just use `std.read(point char const file?) -> point char`, this will take a file path and then give its content, but **make sure to free the content of the file after** so an example will be

```
point char file_content = std.read("somefile.txt")

# some code

free(file_content)
```

to write files you can use `std.write(point char const file?, point char const text) -> int`

## Useful functions

### Time
to get the current time in seconds you can do `std.gettime() -> int` to get the time in unix time

### Randomness

There is those functions:
- `std.random(int min?, int max?) -> int` : returns a value in the specified range
- `std.randomf(int min?, int max?) -> float` : same but for floats
- `std.randomiv(point int values?, int size?) -> int` : selects an index from the specified list, each item has its own weight which can increase its chances of getting selected

## Recap

so all the functions currently added are :

- `std.print(point char const text?) -> ?`
- `std.println(point char const text?) -> ?`
- `std.printI(int value?) -> ?`
- `std.printIln(int value?) -> ?`
- `std.printF(float value?) -> ?`
- `std.printFln(float value?) -> ?`
- `std.input() -> char point`
- `std.read(point char const file?) -> point char` return value must be freed
- `std.write(point char const file?, point char const text?) -> int`
- `std.gettime() -> int`
- `std.random(int min?, int max?) -> int`
- `std.randomf(int min?, int max?) -> float`
- `std.randomiv(point int values?, int size?) -> int`
 