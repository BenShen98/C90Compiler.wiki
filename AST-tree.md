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
 