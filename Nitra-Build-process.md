## Windows 

1. [Build](https://github.com/rsdn/nemerle/wiki/Nemerle-build-process-(for-Nemerle-developers)) or [install](http://nemerle.org/Downloads) Nemerle.
2. Run [Nitra\BuildBoot.cmd](https://github.com/rsdn/nitra/blob/master/Nitra/BuildBoot.cmd).
3. Run [Clear.cmd](https://github.com/rsdn/nitra/blob/master/Clear.cmd).
4. Open VS as Administrator (with Administrator rights).
5. Edit "NuGet Packege Sources". 
  * Add "NuGetSource" with "<Nitra root>\bin\Debug\NuGetSource" url.
  * If you use VS2015 or higher unselect "nuget.org" sourse and create "nuget-old.org" with "https://www.nuget.org/api/v2/" url.
![](https://raw.githubusercontent.com/rsdn/nitra/master/Doc/BuildProcess/NuGet-Packege-Sources-menu.png)
![](https://raw.githubusercontent.com/rsdn/nitra/master/Doc/BuildProcess/NuGet-Packege-Sources-dialog.png)
6. Open and build Nitra.sln.
7. Set as startuo the "Nitra.Visualizer" project to test some language dll.