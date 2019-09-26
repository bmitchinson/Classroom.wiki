# Introduction
This tutorial will show you how to install the dotnet sdk onto your machine, and build a simple ASP.NET Core web API. The code for the tutorial project will be made available in a project repo.
# First Steps
## Installation of .NET Core SDK
* Install the **.NET Core SDK** from the following link: https://dotnet.microsoft.com/download, (Note that in this example I am using .Net Core version 2.2.3, so there is not garuntee that it will work with the latest dotnet 3.0 sdk)
* Once the download has completed and you have run the installer, verify the installation by running the following command in a console window: `dotnet`
* If the installation was successful you should see some information pop up about dotnet and its usage, if the shell says the command could not be found, first verify the installation to ensure that it was installed correctly, and secondly ensure that dotnet is added to your path: https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/. You may need to reload your shell after adding it to path. ex) 
`wireless-nat-inside:~ GMICH$ dotnet`

`Usage: dotnet [options]`
`Usage: dotnet [path-to-application]`

`Options:`
  `-h|--help         Display help.`
  `--info            Display .NET Core information.`
  `--list-sdks       Display the installed SDKs.`
  `--list-runtimes   Display the installed runtimes.`

`path-to-application:`
  `The path to an application .dll file to execute.`
