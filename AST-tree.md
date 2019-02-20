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


#### cast_expression
- 

#### multiplicative_expression
- 

#### additive_expression
- 

#### shift_expression
- 

#### relational_expression
- 

#### equality_expression
- 

#### and_expression
- 

#### exclusive_or_expression
- 

#### inclusive_or_expression
- 

#### logical_and_expression
- 

#### logical_or_expression
- 

#### conditional_expression
- 

#### assignment_expression
- 

#### assignment_operator
- 

#### expression
- 

#### constant_expression
- 

#### declaration
- 

#### declaration_specifiers
- astPtr: right? // the child declaration_specifiers
- astPtr: left // one of storage_class_specifier, type_specifier

#### init_declarator_list
- 

#### init_declarator
- 

#### storage_class_specifier
- enum: type {typedef, extern} //not support static, auto, register

#### type_specifier
- enum: type { void,char,int,long,float,double,signed,unsigned,struct,enum}

#### struct_or_union_specifier
- 

#### struct_or_union
- 

#### struct_declaration_list
- 

#### struct_declaration
- 

#### specifier_qualifier_list
- 

#### struct_declarator_list
- 

#### struct_declarator
- 

#### enum_specifier
- 

#### enumerator_list
- 

#### enumerator
- 

#### type_qualifier // Not implemented 

#### declarator
- astPtr: left? // optional
- adtPtr: right // direct declarator

#### direct_declarator ????
- enum: type { identifier, declarator,
- union: left {string, astPtr}
- astPtr: right? // [] or ()  

#### pointer
- 

#### type_qualifier_list
- 


#### parameter_type_list
- 

#### parameter_list
- 

#### parameter_declaration
- 

#### identifier_list
- 

#### type_name
- 

#### abstract_declarator
- 

#### direct_abstract_declarator
- 

#### initializer
- 

#### initializer_list
- 

#### statement
- 

#### labeled_statement
- 

#### compound_statement
- 

#### declaration_list
- 

#### statement_list
- 

#### expression_statement
- 

#### selection_statement
- 

#### iteration_statement
- 

#### jump_statement
- 

#### translation_unit
- astPtr: right 
- astPtr: left

#### external_declaration
- enum: type {fun_def, declar}
- astPtr: data

#### function_definition
- astPtr: declaration_specifier?
- astPtr: declarator?
- astPtr: declaration_list?
- astPtr: compound_statement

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
 