
```
| MapSyntax = "map" "syntax" RuleName=QualifiedReference ParametersOpt=MapSyntaxParameters? "->" AstName=NitraType; MapSyntaxBody


  syntax MapSyntaxParameters = "(" (RuleMethodParam; ",")* ")";

  syntax RuleMethodParam = Name ":" Type=NitraType;


  syntax MapSyntaxBody
  {
    | Empty       = ";"
    | Expression1 = "{" inl Expr=MapSyntaxExpression "}"
    | Expression2 = "->" Expr=MapSyntaxExpression
    | Inline      = "="  Code=MapSyntaxCode 
    | Extensions  = "{" Extensions=MapExtension+ "}"
      {
        syntax MapExtension = "|" Reference Body=MapSyntaxBody
      }
    | PerMember = "{" Members=MapSyntaxExpressionAstMember* "}"
  }

  syntax MapSyntaxExpressionAstMember
  {
    | ParseTreeFieldExpressionMapping = Expr=MapSyntaxExpression sm "->" sm AstPropertyName=Reference ";" nl
    | ParseTreeFieldCodeMapping = FieldName=Reference sm "=" sm Code=MapSyntaxCode nl
  }

  syntax MapSyntaxExpression
  {
    | Braces = "(" Expr=MapSyntaxExpression ")"
    | This = "this"
    | Identifier = !(ReservedWords !IdentifierPartCharacters) Reference
    | Ast        = QualifiedReference outline_begin_before nl OpenBrace="{" inl Members=MapSyntaxExpressionAstMember* d CloseBrace="}" outline_end_before
    | List       = "[" (ItemExpr=MapSyntaxExpression; "," sm)* "]"
    | OptionSome = "Some" "(" ValueExpr=MapSyntaxExpression ")"
    | OptionNone = "None" "(" ")"
    | Match = "match" "(" Expr=MapSyntaxExpression ")" outline_begin_before nl "{" inl ("|" sm)? (MatchCase; "|" sm)+ d "}" outline_end_before
      {
        syntax MatchCase
        {
          | Inline = Pattern sm "=" inl Code=MapSyntaxCode nl d
          | Expression = Pattern sm "->" inl Expr=MapSyntaxExpression nl d
            }
        }
    | Fold = "fold" "(" ItemName=Name                 sm "in" sm ItemExpr=MapSyntaxExpression
                    ";" sm AccumulatorName1=Name      sm "="  sm InitExpr=MapSyntaxExpression
                    ";" sm AccumulatorName2=Reference sm "="  sm EachExpr=MapSyntaxExpression
                    ")"
    | DefineVariable = "let" sm Name sm ":" sm NitraType sm "=" sm Expr=MapSyntaxExpression sm "in" nl Body=MapSyntaxExpression
    precedence TypeHint:
    | TypeHint = Expr=MapSyntaxExpression sm ":" sm NitraType
    precedence Call:
    | Call = Expr=MapSyntaxExpression "(" (ArgumentExpr=MapSyntaxExpression; "," sm)* ")"
    precedence MemberAccess:
    | MemberAccess = Expr=MapSyntaxExpression "." Reference
  }

```
