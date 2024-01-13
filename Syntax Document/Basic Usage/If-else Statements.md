# If-else Statements

## Usage of `if-else`

```phi
if (){
    <code>
}
else if (){
    <code>
}
else{
    <code>
}
//If the corresponding code block has only one line, you can omit curly braces
```

## Example of `if-else`

```phi
import io;
import os;
var age = io.get_number("What's your age?", "Wrong input! Try again:");
if (age < 0)
    io.print("Invalid input!");
else if (age < 18)
    io.print("You can't drink!");
else
    io.print("You can drink!");
os.system("pause");
```
