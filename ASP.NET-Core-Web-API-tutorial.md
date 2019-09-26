# Introduction
This tutorial will show you how to install the dotnet sdk onto your machine, and build a simple ASP.NET Core web API. The code for the tutorial project will be made available in a project repo.
# First Steps
## Installation of .NET Core SDK
* Install the **.NET Core SDK** from the following link: https://dotnet.microsoft.com/download, (Note that in this example I am using .Net Core version 2.2.3, so there is not garuntee that it will work with the latest dotnet 3.0 sdk)
* Once the download has completed and you have run the installer, verify the installation by running the following command in a console window: `dotnet`
* If the installation was successful you should see some information pop up about dotnet and its usage, if the shell says the command could not be found, first verify the installation to ensure that it was installed correctly, and secondly ensure that dotnet is added to your path: https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/. You may need to reload your shell after adding it to path.
## Code Editor or IDE
* Next you will need to install your favorite text editor or IDE. For .NET Core development I prefer either Visual Studio Code or Visual Studio. Visual Studio Code is free, and there are extensions and packages that make C# and .NET Core development convenient. Visual Studio is a heftier full featured IDE, and there is a community edition for both Mac and PC that is free. In addition Visual Studio has a lot of built in code scaffolding for .Net Core projects that you may find useful or interesting.
### Visual Studio Code (Recommended)
* Download: https://code.visualstudio.com/
* Packages for .Net Core Development: **C# for Visual Studio Code (powered by OmniSharp)** and **NuGet Package Manager**
* Packages can be downloaded and installed from the sidebar of Visual Studio Code
### Visual Studio
* Download: https://visualstudio.microsoft.com/
* After downloading the community edition ensure that you have selected the Web development package that includes the C# compiler and ASP.Net Core libraries. After that you will have everything you need to begin development.