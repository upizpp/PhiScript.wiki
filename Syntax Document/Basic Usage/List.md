# List Syntax

## Usage of List Syntax

```phi
var <variable name> = [ <value>, <value>, ... ];
```

## Example of List Syntax

```phi
import io;
import os;

var n = io.get_number("Please input a number：", "Please input a positive number:");
var fib = [];
fib.push_back(1);
fib.push_back(1);
for (var i = 2; i <= n; i += 1)
    fib.push_back(fib[i - 1] + fib[i - 2]);
for (var i = 0; i < n; i += 1)
    io.print(fib[i]);
os.system("pause");
```
