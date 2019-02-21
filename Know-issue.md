# C90 to AST

## `1 shift/reduce conflict` from bison
This is fine, and it was caused by the _dangling else problem_. It was [handled properly by default](http://www.quut.com/c/ANSI-C-grammar-FAQ.html).

# unsupoorted C
- [ ] `return 1,2,3` (should have side effect, only return 3)
- [ ] K&R-style function
  ```C
  int foo(a, b)
  int a;
  double b;
  {
    ...
  }
  ```