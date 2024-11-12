Here is some things you can do with the string library (there will be more later):

First to create a string you do it like that:
```
string struct var_name_here = string.create("TEXT")
```
Don't forget to put the header
```
import "string.ca"
```
If you need to change the value, you do it like that:
```
var_name_here = string.set(var_name_here, "TEXT")
```
If you need to get the length of a string, you can do it like that:
```
int length = string.length(var_name_here)
```
If you need to remove a character from a string by an index you do it like that:
```
var_name_here = string.removeAt(var_name_here, 3) # 3 can be anything, but must be an int
```
If you need to add a single character you do that:
```
var_name_here = string.pushChar(var_name_here, 's') # 's' can be any chars
```