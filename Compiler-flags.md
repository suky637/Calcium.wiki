The compiler has some flags that you can use

The minimal compiler setup for flags is:
```
Calcium -f <file>
```

This will output an executable

To use your functions from Calcium to C, you'd rather pick something like:

```
Calcium -f <file> -c
```

If you want to calculate the time it took to compile, just use the -t flag like:
```
Calcium -f <file> -c -t
```