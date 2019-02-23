# Additional note
* [short-circuit](https://softwareengineering.stackexchange.com/questions/201896/what-is-short-circuiting-in-c-like-languages)
  * INCLUDING Logical AND operator `&&`, Logical OR operator `||`, Conditional operator `?`
* For class `iteration_statement`
  * constructor for both `While` and `Do While` are BOTH **Expression** **FIRST**, then statement
* Scope for `for`,`while` loop [ref](https://en.cppreference.com/w/cpp/language/for)
    * As is the case with `while` loop, if statement is a single statement (not a compound statement), the scope of variables declared in it is limited to the loop body as if it was a compound statement.
  
     ```C
     for (;;)
         int n;
     // n out of scope
     ```
  * While in C++, the scope of the init-statement and the scope of statement are one and the same, in C the scope of statement is __nested within__ the scope of init-statement:
     ```C
     for (int i = 0; ; ) {
         long i = 1;   // valid C, invalid C++
         // ...
     }
     ```
* type cast are **RIGHT**_associative
  ```C
  unsigned char x= 255;
  std::cout << (int)x << "!\n"; // unsigned char ->  unsigned int -> int (NOT SURE, default case), return 255
  std::cout << (int)(signed char)x << "!\n"; unsigned char -> char -> int, return -1
  ```