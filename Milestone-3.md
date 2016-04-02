#### Parsing
* Incremental parsing.
* Parameterized rules. Parameters allow you to avoid duplication of rules. Parameters can be other rule or primitive type (string or int).
Example:
`syntax Tag<Name> = "<" Name Attribute* ">" Content* "</" Name ">";`
* Semantic predicates - predicates which operate on Rule Parameters. Semantic predicates and parameterized rules allows us to parse identation based grammars and other context-sensitive grammar (like "raw" string literals from C++ 11).

#### Transformation
* DSL for code generation

### Backends
* Genegation of executable images
* Save metadata and code in format supported by backend
* Load metadata from format supported by backend
* Implement .Net Backend

#### Semantic analisis (typing)
* Incremental reset and update dependent properties (DP). For example: re-evaluate DP of separate method and evaluate DP of methods in lazy maner.
* Support serialisation on loading  & deserialisation on unloading for AST, declarations and symbols (to prevent parsing on a project loading)

# IDE support
* API for quickfix on compiler messages
* Code formatting
* Rename refactoring
* Refactoring API - change projects, change code
* Miscellaneous
 * Expand/collapse selection
 * Complete statement

#### Languages support
* Nemerle
* C#
