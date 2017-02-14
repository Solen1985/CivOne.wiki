The information on this page is out of date and needs to be rewritten!

***

I recommend you use Visual Studio Code for development, as it will automatically format the files in the right way.

## Building with Visual Studio Code
* Debugging is not supported in Windows.
* I have not tested this project in Visual Studio, only in Visual Studio Code, but it will probably work in Visual Studio without any issues. If you wish to contribute code, please use Visual Studio Code.
* You can change the compiler by editing the "args" setting in ~/.settings/tasks.json. You can choose msbuild (.NET) or xbuild (Mono).
* If you do not have Visual Studio 2015 installed, you can also download the Microsoft Build Tools 2015: https://www.microsoft.com/en-us/download/details.aspx?id=48159
* You should have a PATH reference to msbuild (for .NET) or xbuild (for Mono). Open Computer Properties > Advanced system settings > Enviromental variables.
	- msbuild: Add "C:\Program Files (x86)\MSBuild\14.0\Bin" (or similar, try to find MSBuild.exe in explorer) to the PATH variable
	- xbuild: Add "C:\Program Files (x86)\Mono\bin" (or similar, try to find xbuild.bat in explorer) to the PATH variable
	You need to restart Visual Studio Code for the PATH settings to work.
* To build, press Ctrl+Shift+B
* To run, press Ctrl+Shift+P to open the command palette:
	- To launch, type the following command and press enter: task run
	- To run setup, type the following command and press enter: task setup
* Alternatively, you can run build.bat from the command-line:
	- To compile: build [msbuild|xbuild] build
	- To run: build [msbuild|xbuild] run
	- To run setup: build [msbuild|xbuild] setup

## Building with Microsoft Visual Studio 2015
Note: While this is problably the easiest way to get the project running, it is not recommended if you plan on contributing code. Visual Studio will make unwanted changes to the project file and it will probably mess with the line endings and tab indents.
* (TODO)

## Building and running without Visual Studio (Code)
(TODO)