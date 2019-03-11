# The table below shows the interface for mp function.

If both input and output are NONE, the function __MUST__ invotaked by `mp()`, __not__ `mp(Result& result)`


| class name | input | output | remark |
|-------|-------|--------------|------|
| declaration | none| type |
| declaration_specifiers  | type  | type |
| type_specifier | type | type  |
| init_declarator | type | none |
| declarator | none | name |
| initializer | type | none |
| __(from expression)__ <br> assignment_expression | NONE | NONE | call `mp()`, check if is type 2, **ignore** code like `{1+2}`
| __(from assignment_expression/ initializer )__ <br> assignment_expression | id, type | NONE | call `mp(Result&)`
| conditional_expression |id, type | |
| algebra | id, type |




