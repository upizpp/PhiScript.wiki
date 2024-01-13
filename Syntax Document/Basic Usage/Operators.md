# Operators Syntax

There are **39** operators in PhiScript!

```cpp
//Operators defined in PhiScript
//In src/phi/phi_std.cpp
static const search_container operators{
    "+", "-", "*", "/", "%", "**", "-", "~", "|", "&", "^", "@", "@@", "<<", ">>", "==", "!=", "<", "<=", ">", ">=", "&&", "||", "!", "^^", "=", "+=", "-=", "*=", "/=", "%=", "&=", "|=", "^=", "<<=", ">>=", ".", "..", "..."
};
```

## Usage of Operators

```phi
<var/value> <operator> <var/value>
```

## Example of Operators

```phi
import io;
import os;
var a = 10;
var b = 20;
var c = a + b;
io.print(c);
os.system("pause");
```
