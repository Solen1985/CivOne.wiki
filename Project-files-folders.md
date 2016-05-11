CivOne has the following files/folder layout:

```
[.vscode]
[bin]
[data]
[obj]
[settings]
[src]
.gitignore
build.bat
CivOne.projitems
civone-mac
CivOne.Unix.csproj
CivOne.Win32.csproj
demo.bat
LICENCE
README.md
setup.bat
```

##Directory: .vscode
This directory contains .json files that are used by Visual Studio Code. They contain the configuration used to compile and launch the code.

##Directory: bin
This directory contains the executable CivOne.exe. You can run the game by opening this file (Windows) or by running the following from a terminal (Linux/MacOS X):
```
mono CivOne.exe
```

##Directory: data
This directory must be created in order to run CivOne. You must put your Sid Meier's Civilization game files into this directory.

##Directory: obj
This directory is used by your compiler to store temporary files. It can safely be removed, it will be created each time you compile the project.

##Directory: settings
This directory contains saved settings.

##Directory: src
This directory contains the source files. It must only contain .cs files. Anything else does not belong here.

##File: .gitignore
This file is used by git. It contains information about files and folders that should not be committed when you make changes.

##File: build.bat
This file is used on Windows to build and run CivOne.

##File: CivOne.projitems
The shared project items file, which references all code files that are used for every platform.
This (XML) file is used by the compiler. For more infomation: <https://msdn.microsoft.com/en-us/library/dd576348.aspx>

##File: civone-mac
This file is needed to create a MacOS X launcher package.

##File: CivOne.Unix.csproj
The Unix project file, which is used to compile CivOne for *nix operating systems (like Linux and OS X).
This (XML) file is used by the compiler. For more infomation: <https://msdn.microsoft.com/en-us/library/dd576348.aspx>

##File: CivOne.Win32.csproj
The Win32 project file, which is used to compile CivOne for Windows.
This (XML) file is used by the compiler. For more infomation: <https://msdn.microsoft.com/en-us/library/dd576348.aspx>

##File: demo.bat
This file is used on Windows to show the demo screen.

##File: LICENCE
This file contains the CC0 Legal Code. In short, it tells you that CivOne belongs to the public domain, that it is free and has no copyrights. For more information: <http://creativecommons.org/publicdomain/zero/1.0/>

##File: README.md
This file contains (or will contain) the game manual.

##File: setup.bat
This file is used on Windows to start CivOne setup.