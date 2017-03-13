I recommend you use Visual Studio Code for development, as it will automatically format the files in the right way. If you wish to contribute code, please use Visual Studio Code.

## Building with Visual Studio Code
* You need to install the .NET Core 1.1, available here: https://www.microsoft.com/net/core#linuxubuntu
* You also need to install the C# for Visual Studio Code (powered by OmniSharp) extension, which will automatically be recommended once you open the project
* Open the project folder with Visual Studio Code
* VScode will ask you to Restore depencencies, click on the Restore button
* To build the project, press Ctrl+Shift+B
* To build and run the project, press F5
* To build and run the project without debugging as debugging may not work in Windows, press Ctrl+F5 or click "Debug", then "Start Without Debugging"
* Under the debug tab, there's a couple of options available:
	- Launch Game will run the game normally
	- Launch Setup will start the game with the Setup screen
	- Launch Demo will show a demo screen
	- Attach to process will allow you to bind the debugger to an already-running instance. You will probably not need this option

## Building and running without Visual Studio Code
* You need to install the .NET Core 1.1, available here: https://www.microsoft.com/net/core#linuxubuntu
* Open a terminal and browse to the CivOne folder
* The first time, you need to run the following command: `dotnet restore`
* After that, you can build the project by typing: `dotnet build`
* You can run the project by typing: `dotnet run`