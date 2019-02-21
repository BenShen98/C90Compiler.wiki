# Responsibility

##  void py(std::string& dst)
The dst is the return variable, dst may be overridden during the function call.
- dst SHOULD be an empty string input

## functions
```c
int foo(int x, int y){...}
```

```Python
def foo(x,y):
   ...
```
In example above
- `def `,`:`,`\t` belong to function_definition **INCLUDING the `\t`**
- `foo(x,y)` belong to declarator
- `...` belong to compound_statement **EXCLUDING the `\t`**