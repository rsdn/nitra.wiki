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
* Go to definitions
* Find all references
* Keyword completion
* Symbol completion

#### Projects and solutions - _done_
* Client/Server IDE Engine - _done_
* Visual Studio plug-in generation - _done_
* Support Nitra driven languages (files) in VS solution/projects - _done_

#### Bootstrapping - *in the work*
* Move typing of Nitra on Dependent Properties - **in the work**
* Move code generation on new Nitra Symbols - **in the work**

#### Completing this phase means we can do the following:
* Implement semantic analisis (typing) engine.
* Implement IDE support for Nitra powered languages.
