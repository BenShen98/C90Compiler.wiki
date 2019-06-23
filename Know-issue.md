# C90 to AST

## `1 shift/reduce conflict` from bison
This is fine, and it was caused by the _dangling else problem_. It was [handled properly by default](http://www.quut.com/c/ANSI-C-grammar-FAQ.html).

# unsupported C
- [ ] K&R-style function
  ```C
  int foo(a, b)
  int a;
  double b;
  {
    ...
  }
  ```

- [ ] Switch statement\
This support can be added by doing reorder the child nodes under the switch, making all the `case` flow to the top, with their corresponded `statement`, then generate the binary for it.\
But this was not implemented due to the time constant.