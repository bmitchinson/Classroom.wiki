# Introduction
This tutorial will show you how to install the dotnet sdk onto your machine, and build a simple ASP.NET Core web API. The code for the tutorial project will be made available in a project repo. First some background on terminology since Microsoft chose quite a confusing naming scheme for their frameworks
1. .Net Core is the cross platform version of the .NET framework, which is the only version Microsoft will be supporting in the future.
2. .Net and .Net Core are general software application frameworks that are not necessarily geared towards web development or the web in general. They contain a myriad of useful libraries for accomplishing common programming tasks that can be used both in Desktop applications as well as Web apps. We will use these libraries extensively in our project.
3. ASP.Net core is the web application framework that we will be using in this tutorial and in the backend of the project. There are two flavors of ASP.Net Core: ASP.Net Core MVC, and ASP.Net Core Web API. ASP.Net Core MVC is a framework for creating server side applications with the razor html templating engine, which blends C# and html code seamlessly. ASP.Net Core Web API allows us to create a RESTful service for usage with a front end framework such as React, which is the approach we will be taking.
# First Steps
## Installation of .NET Core SDK
* Install the **.NET Core SDK** from the following link: https://dotnet.microsoft.com/download, (Note that in this example I am using .Net Core version 2.2.3, so there is not garuntee that it will work with the latest dotnet 3.0 sdk)

([Here's a link for archived .Net Core versions](https://github.com/dotnet/core/blob/master/release-notes/download-archive.md) - Ben)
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
## Initializing the Application
* Now that our SDK and our code editor has been installed it is time to go ahead and create the root of our application. Open up a terminal window and navigate to a new empty directory somewhere on your computer. I will call mine _tutorial_. Enter the following commands into the terminal to create the project directory and scaffold a new empty ASP.Net Core Web API:
1. `mkdir tutorial`
2. `cd tutorial`
3. `dotnet new webapi`
4. `code` (If using vs code, this will open the current folder in vs code)
* Now that we have scaffolded the application, do a quick check to ensure everything is running on your system by running the application (F5 in vs code or the run arrow at the top of the page in Visual Studio). The application should start up and open a browser window for you. After the browser window has been opened on localhost, go ahead and navigate to the following URL: https://localhost:{PORT}/api/values . After navigating to this URL (while the application is running,) you should see a JSON returned with some values. Go ahead and exit the application once you have conducted this test. **Note that the port is some random value assigned by the .Net runtime (usually 5001)**
# The components of an ASP.Net Core web API
## Program.cs
* Program.cs is the entry point of the application, we wont delve too much into this part of the application so it is enough just to know that this is the main method of the application that is responsible for setting up the host and becoming ready to receive requests. Any development changes we make to this portion of the project will be quite minimal, and for the most part will have to do with configurations and extension methods that we would like to run at runtime, (such as seeding a database for example).
## Startup.cs
* Startup.cs contains two methods that are integral to ASP.Net Core applications, Configure Services and Configure.
### Configure Services
* Configure Services allows us to add services to the application for a variety of purposes. I know that sounds very vague, but that is because ConfigureServices can be used to accomplish quite a few goals. We can "Register" services that we create or we can register services that are part of the ASP.Net Core library. For example the first service that is registered automatically is MVC, which handles the logic for an MVC architecture (more on that later.) We can also add services such as authentication, Entity Framework Core (for db access), and others.
### Configure
* Configure allows us to configure how the http request pipeline is handled based upon the configuration that is used. In the example application we see the following code: <br/>
`if (env.IsDevelopment())`<br/>
`{`<br/>
    `app.UseDeveloperExceptionPage();`<br/>
`}`<br/>
The preceeding code does two things:
1. It checks the environment that the application is running in (in our case when using `dotnet run` on the command line or running from editor development) and
2. It added some **Middleware** that inspects the request as it comes in and behaves accordingly. In the case of the method UseDeveloperExceptionPages it simply means that if a request results in an HTTP status code of 500 (internal server  error)  some useful information will be displayed to the developer that can be used to diagnose the error. **This only occurs in devlopment by default since it exposes security vulnerabilites**
## Controllers
* Controllers are an integral component of ASP.Net Core Web APIs and ASP.Net Core MVC applications, these methods represent the http endpoints that we will create during the development of our application. Open the controllers folder and examine the default controller class _ValuesController.cs_.
* Examine the comments above each controller action and start the application again. Mess around with the application and get a intuitive feel for how each controller action behaves. ex) Try accessing https://localhost:{PORT}/api/values/5 and see what happens. Try to understand how each of the controller actions works from a users perspective who is trying to call this API.
* Now create a new class in the Controllers directory called _HelloController.cs_. Enter the following code to get started: <br/>
`using Microsoft.AspNetCore.Mvc;` <br/>

`namespace tutorial.HelloController` <br/>
`{` <br/>
    `[Route("api/[controller]")]` <br/>
    `[ApiController]` <br/>
    `public class HelloController : ControllerBase` <br/>
    `{}` <br/>
`}` <br/>
* In the preceeding code we have simply made an api controller that does nothing. Notice the attribute `[Route("api/[controller])]` and [ApiController] before the class declaration. Here we are simply telling ASP.Net Core how to construct the routing schema for this particular controller. In our case our routing schema will be the follows: **{base URI}/api/hello/{Controller Action}/{Optional  params}**.
* Next we will add a very simple method as follows: <br/>
`        [HttpGet]` <br/>
        `public ActionResult<string> Get()` <br/>
        `{` <br/>
            `return "Hello from ASP.Net Core";` <br/>
        `}` <br/>
* Now save your file, and start the application. Navigate to **https://localhost:{PORT}/api/hello** and you should see the return value for the method we just defined.
# Conclusion
* This concludes how to setup the .NET Core SDK and an extremely basic ASP.Net Core Web API application. At a future date I will post a tutorial on more in depth features such as the MVC architecture in ASP.Net Core, model binding, database access using entity framework core, and other important features.