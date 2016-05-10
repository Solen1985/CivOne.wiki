CivOne is being developed for .NET 4.5/Mono and it is intended to run on Windows, MacOS X and Linux. To build/run CivOne, you need the following:
* Visual Studio Code: <https://code.visualstudio.com/>
* .NET Framework 4.5 (Windows only): <https://www.microsoft.com/en-us/download/details.aspx?id=30653>
* Mono (Linux, MacOS, optional on Windows): <http://www.mono-project.com/>
* The original game files for Sid Meier's Civilization. They should be placed in the ~/data/ directory. For more information: <https://github.com/SWY1985/CivOne/wiki/Project-files-folders>

After you've downloaded and installed the proper tools you can download or clone CivOne.
In Visual Studio Code, choose File > Open Folder...
Choose the folder where you downloaded CivOne.
Now follow the platform specific instructions.

## Windows
* Debugging is not supported in Windows.
* I have not tested this project in Visual Studio, only in Visual Studio Code, but it will probably work in Visual Studio without any issues.
* You can change the compiler by editing the "args" setting in ~/.settings/tasks.json. You can choose msbuild (.NET) or xbuild (Mono).
* You should have a PATH reference to msbuild (for .NET) or xbuild (for Mono). Open Computer Properties > Advanced system settings > Enviromental variables.
	- msbuild: Add "C:\Program Files (x86)\MSBuild\12.0\Bin" (or similar, try to find MSBuild.exe in explorer) to the PATH variable
	- xbuild: Add "C:\Program Files (x86)\Mono\bin" (or similar, try to find xbuild.bat in explorer) to the PATH variable
	You need to restart Visual Studio Code for the PATH settings to work.
* To build, press Ctrl+Shift+B
* To run, press Ctrl+Shift+T
* Alternatively, you can run build.bat from the command-line:
	- To compile: build [msbuild|xbuild] build
	- To run: build [msbuild|xbuild] run

## Linux
* I have only tested this on a 64 bit build of Visual Studio Code for Linux, but it should work on a 32 bit version as well.
* You need to install the latest version of Mono from the Mono website (<http://www.mono-project.com/>), the default Mono package from Ubuntu Linux did not work for me.
* To compile the project, press Ctrl+Shift+B.
* You can run and debug, the project by pressing F5, or by clicking the Debug icon in the toolbar (left) and pressing the Play button.
	- To launch: Select Launch CivOne from the dropdown list.
	- To setup: Select Setup CivOne from the dropdown list.
* Alternatively, you can build and run from the terminal:
	- To compile: xbuild CivOne.csproj
	- To run: bin/CivOne.exe
	- To run setup: bin/CivOne.exe setup

## MacOS X
CivOne runs on Mac OS X 10.6 and higher, but Visual Studio Code requires OS X 10.10 or higher. For the best development environment, please use OS X 10.10 or hight with Visual Studio Code.
### Building and running on OS X 10.10
* You need to download the following packages:
	- Visual Studio Code: <https://code.visualstudio.com/>
	- Mono 32-bit (the Universal Installer did not work for me): <http://www.mono-project.com/download/#download-mac>
* (work in progress, more instructions coming soon)