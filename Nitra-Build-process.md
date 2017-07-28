## Windows 

You should have installed:
* Visual Studio 2017 or higher (any edition).
* Visual Studio SDK ([you need enable Visual Studio Extensibility Tools option in VS installer](https://msdn.microsoft.com/en-us/library/mt683786.aspx?f=255&MSPPError=-2147217396))

Steps:

1. [Build](https://github.com/rsdn/nemerle/wiki/Nemerle-build-process-(for-Nemerle-developers)) or [install](http://nemerle.org/Downloads) Nemerle. Note: You **must have the latest version** of Nemerle!
2. Clone the Nitra repo from https://github.com/rsdn/nitra. We recommends use GitExtentions (http://sourceforge.net/projects/gitextensions) for work with GIT. **Use the shortest root path**. Make sure there are **no spaces in the path**. For example: `С:\Projects\Nitra`. Long root path can lead to fail of building process.
3. Run [Clear.cmd](https://github.com/rsdn/nitra/blob/master/Clear.cmd) if you updated source.
4. Run [BuildBoot.cmd](https://github.com/rsdn/nitra/blob/master/BuildBoot.cmd).
5. Open VS as Administrator (with Administrator rights).
6. Open and build NitraTools.sln (if you not need IDE plugins to build), Nitra-Stagt1.sln (for full build) or Nitra.sln (for two stage build).
7. "Set as StartUp" the "Nitra.Visualizer" project to test some language dll.