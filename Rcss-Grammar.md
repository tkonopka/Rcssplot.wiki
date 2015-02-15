
The Rcss parser is loosely based on the grammar below. It is a simplified
version of the css grammar used in web design. 


```
stylesheet
  : [ ruleset ]*
  ;
ruleset
  : simple_selector [ ',' simple_selector ]*
    '{' declaration? [ ';' declaration? ]* '}'
  ;
simple_selector
  : IDENT [ class ]*
  | [ class ]+
  ;
class
  : '.' IDENT
  ;
declaration
  : property ':' expr 
  ;
property
  : IDENT 
  ;
expr
  : term [ term ]*
  ;
term
  : NUMBER | STRING | IDENT | HEXCOLOR 
  ;
```

The Rcss parser is only *loosely* based on this grammar in the sense that
it is coded by hand, not computer-generated with a compiler.


## Comparison to web css

Compared to the [grammar of css](http://www.w3.org/TR/CSS21/grammar.html) used in web design, the above grammar is rather small. Some features of web css that are not implemented here include support for IDs, combinators, and pseudo-classes.

