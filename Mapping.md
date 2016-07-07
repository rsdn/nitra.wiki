
```
| MapSyntax = "map" sm "syntax" sm RuleName=QualifiedReference ParametersOpt=MapSyntaxParameters? sm "->" sm AstName=NitraType MapSyntaxBody


  syntax MapSyntaxParameters = "(" (RuleMethodParam; "," sm)* ")"

  syntax RuleMethodParam = Name sm ":" sm Type=NitraType


  syntax MapSyntaxBody
  {

```
