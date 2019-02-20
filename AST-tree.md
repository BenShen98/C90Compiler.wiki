# AST class inheritance

#### primary_expression
- enum: type {identifier, const, str, expression}
- union: data {...}

#### postfix_expression 
- enum: type {primary_expression, op_square, op_func, op_dot, op_ptr, op_inc, op_dec}
- astPtr: right  // the right ptr point to class dependes on type
- astPtr: left // always to postfix_expression OR primary_expression


#### argument_expression_list
- astPtr: right 
- astPtr: left

#### unary_expression
- enum:type {postfix_expression, increment, decrement,unaryvar,sizeof, sizoftype}
- astPtr : right // depends on type
- astPtr : left  // depends on type

#### unary_operator
- enum: type {ref, deref,pos,neg,not}
//ignore ~



# pseudocode
#### parent tree (interface)
```C
class AST {
 virtual void to_py() =0;
 virtual void to_mp() =0;
}
typdef AST* astPtr
```


#### primary expression (example)
```C
enum PrimaryExpressionType {identifier, const, str, expression}
union PrimaryExpressionData{
string: id,
string: constant
string: str
expression* exp
}

class PrimaryExpression : public AST{
  PrimaryExpressionType type;
  PrimaryExpressionData data;

  void foo(){
    switch (type){
      case identifier:
        string result=data.id;
        break;
      case constant:
        string result=data.constant;
        break;
      case exp:
        expression* result=data.exp;
        break;
      }
  }
}
```
 