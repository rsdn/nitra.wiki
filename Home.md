== Overview ==

Nitra is a [language workbench](http://martinfowler.com/bliki/LanguageWorkbench.html). You can use Nitra to create or extend a [general-purpose programming language](https://en.wikipedia.org/wiki/General-purpose_language) or a domain-specific language ([DSL](https://en.wikipedia.org/wiki/Domain-specific_language)).

You create extended “grammar” of your language in textual form. Nitra compiles this “grammar” and produce:
* Extensible parser with automated error recovery.
* Parse Tree with comprehensive information about the code.
* AST (Abstract Syntax Tree).
* Set of symbols, name binding and resolving subsystem.
* IDE plugin with basic IDE services.

Any Nitra based language can be extended with additional syntax rules even during parsing process.

Following screenshot shows Resharper plugin for C# language implemented in Nitra. This plugin (like any other Nitra plugin) supports: syntax highlighting, symbol highlighting (such as class and method names etc.), navigation (goto declaration, find usages, etc.), validation and real-time error reporting/highlighting. File extension ‘.ncs’ is used to avoid conflict with Visual Studio and ReSharper language service.

![](https://pbs.twimg.com/media/CPq-R9zUcAAlYLB.png:large)

The plugin was generated from [language specification DSLs](https://github.com/JetBrains/Nitra/tree/master/Grammars/CSharp/CSharp.Grammar/CSharp).

== Development ==

[Nitra Build process]
