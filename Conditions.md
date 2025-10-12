To create conditions you can do the following

- use a while loop
- use an if statement

Both works the same, except that the while loop will repeat until the condition is false, so we're going to focus on the if statement

## Simple conditions (the classics)

- `==`
- `!=`
- `>`
- `<`
- `>=`
- `<=`

## Adding multiple conditions

- `and`
- `or`

## Math related conditions

- `<variable> el [0, 1000]` means if the variable is in 0-1000 (inclusive)
- `<variable> eln [0, 1000]` means if the variable is not in 0-1000 (inclusive)
- `<variable> el [0, +inf[` means if the variable is from 0 to infinity
- `<variable> el ]5, 10[` means if the variable is between 5 to 10 but not 5 or 10
- `<variable> el [5, 10[` means if the variable is between 5 to 10 but not 10
- `<variable> el [5, 10]u[15, 20]` means if the variable is between 5 to 10 OR 15 to 20
- `<variable> el ]-inf, 10]` means if the variable is under 10 or 10