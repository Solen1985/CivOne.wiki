The information on this page is out of date and needs to be rewritten!

***

I recommend you use Visual Studio Code for development, as it will automatically format the files in the right way.
## Building with Visual Studio Code
* You need to download the following:
	- Visual Studio Code: <https://code.visualstudio.com/>
	- Mono (use the latest version from the website): <http://www.mono-project.com/download/#download-lin>
* You need to install the latest version of Mono from the Mono website (<http://www.mono-project.com/>), the default Mono package from Ubuntu Linux did not work for me.
* To compile the project, press Ctrl+Shift+B.
* You can run and debug, the project by pressing F5, or by clicking the Debug icon in the toolbar and pressing the Play button.
	- To launch: Select Launch CivOne from the dropdown list.
	- To setup: Select Setup CivOne from the dropdown list.
* Alternatively, you can build and run from the terminal:
	- To compile: xbuild CivOne.csproj
	- To run: bin/CivOne.exe
	- To run setup: bin/CivOne.exe setup

## Building and running without Visual Studio Code
(TODO)