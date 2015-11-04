[Watch a Getting Started video here (but please read below as configuration might have changed)](https://youtu.be/svN4pzbhEA0)

[![Sitecore Habitat - Getting Started](http://img.youtube.com/vi/svN4pzbhEA0/0.jpg)](http://www.youtube.com/watch?v=svN4pzbhEA0)

> **Please note** that the project assumes the following settings:
> 
> *Source location:* C:\projects\Habitat\  
> *Website location:* C:\websites\Habitat.local\  
> *Website URL:* http://habitat.local/
>
> To change these settings see the "Configuring your settings" below

###Habitat uses the following:

* Sitecore XP 8.1 
* Visual Studio **2015**
* ASP.NET MVC
* NuGet
* Web Essentials
* Sitecore Rocks
* [Unicorn 3](https://github.com/kamsar/Unicorn)
* Gulp [gulpjs.com](http://gulpjs.com/)
* Sass [sass-lang.com](http://sass-lang.com/install)
* Node (npm) [npmjs.com](https://www.npmjs.com/)

###To install:

1.  Clone this repository to your local file system.
2.  Set up a clean Sitecore 8.1 website in the URL http://habitat.local/ and the location C:\Websites\Habitat.local\ (We recommend using [Sitecore Instance Manager](https://marketplace.sitecore.net/Modules/S/Sitecore_Instance_Manager.aspx))
3.  Restore npm modules (run 'npm install' in the root of repository)
4.  Open the solution in Visual Studio
5.  Open the Visual Studio 2015 Task Runner Explorer (View | Other Windows | Task Runner Explorer)
6.  Run the Copy-Sitecore-Lib task
7.  Rebuild the solution in Visual Studio 2015
8.  Run the Publish-Framework-Projects task
9.  Run the Publish-Domain-Projects task
10.  Run the Publish-Project-Projects task
11. Configuring your settings

To change the standard location of source, website files and website URL modify the following files:

* /Solution Items/z.Habitat.DevSettings.config
* /Solution Items/gulp-config.js  
* /Solution Items/publishsettings.targets

12.  Open [/unicorn.aspx](http://habitat/unicorn.aspx) and synchronize the items to your project. **Start with the Habitat configuration**
13.  Be productive!

###Gulp

The project is configured to run Gulp through the taskrunner in Visual Studio 2015. 

* The **Publish** tasks will publish all projects to the website location (see configuration below)
* The **Auto-Publish-Design** automatically publishes .css files when changed (Configure Sass compilation in Visual Studio)

###