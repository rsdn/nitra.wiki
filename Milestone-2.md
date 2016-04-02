#### Parser - _done_
* Dynamic extensibility (like Nemerle)
* Extensible priority tables (to use named priority table instade of binding power constants)

#### Type system - _done_
* AST
  * AST DSL - The "declaration" and the "ast" syntax constructions.
  * Mapping: Parse Tree -> AST
  * Dependent Properties Language - language for collecting data on AST (analogue of attribute grammar).

#### Symbols - _done_
* Declaring. Symbols are declared inside (as part of) "declaration".
* Dependent properties (analogue of attribute grammar).
* Dependent methods
* Dependent (staged) types
* Names binging

#### Scopes - _done_
* Binging
* Resolve API

#### IDE support API - _done_
* Symbols highlighting
* Error highlighting
* Go to defenitions
* Find all references
* Keyword completion
* Symbol completion

#### Projects and solutions - *in the work*
* Client/Sertver IDE Engine - **in the work**
* Visual Studio plagin generation - **in the work**
* Support Nitra driven languages (files) in VS solution/projects - **in the work**

#### Completing this phase means we can do the following:
* Implement (semi)automatic VS support for these ASTs
* Implement project and solutions support
* Implement basic IDE supprt