[Watch a Getting Started video here (**but please read below as configuration might have changed**)](https://www.youtube.com/watch?v=FNqKZN9DH5I&feature=youtu.be)

[![Sitecore Habitat - Getting Started](http://img.youtube.com/vi/svN4pzbhEA0/0.jpg)](https://www.youtube.com/watch?v=FNqKZN9DH5I&feature=youtu.be)

> **Please note** that the project assumes the following settings:
> 
> *Source location:* C:\projects\Habitat\  
> *Website location:* C:\websites\Habitat.local\  
> *Website URL:* http://habitat.local/
>
> To change these settings see the "Configuring your settings" below

###Prerequisites

**Please check the [[Resources|04 Resources]] page for the tools needed**

###To install:

1.  Clone this repository to your local file system.
2.  Set up a clean Sitecore 8.1 website in the URL http://habitat.local/ and the location C:\Websites\Habitat.local\ (We recommend using [Sitecore Instance Manager](https://marketplace.sitecore.net/Modules/S/Sitecore_Instance_Manager.aspx)).
3. Install the Webforms for Marketers module
3.  Restore npm modules
    * Make sure you have the version 4+ of node.js [Download here](https://nodejs.org/)
    * Open an administrator command-line and run 'npm install' in the root of repository.
4.  Open the solution in Visual Studio.
5.  (optional) Configuring your settings if you are using other settings than default:  
    To change the standard location of source, website files and website URL modify the following files: 
    * /Solution Items/z.Habitat.DevSettings.config
    * /Solution Items/gulp-config.js  
    * /Solution Items/publishsettings.targets
6.  Open the Visual Studio 2015 Task Runner Explorer (View | Other Windows | Task Runner Explorer).
7.  Run the _01-Copy-Sitecore-Lib_ task.
8.  Rebuild the solution in Visual Studio 2015 to restore nuget packages.
9.  Run the _02-Publish-All-Projects_ task.
10.  Run the _03_Apply-Xml-Transform_ task.
11.  Open [/unicorn.aspx](http://habitat.local/unicorn.aspx) and synchronize the items to your project. 
    * **Note: The order of execution is important!:**
        * Start with the Foundation.Serialization project
        * Next the Foundation.* projects
        * Then the Feature.* (except .website) projects
        * Conclude with the Habitat.Website project
    * **Alternately:** run the following URL: http://habitat.local/unicorn.aspx?verb=Sync&configuration=Foundation.Serialization%5EFoundation.Assets%5EFoundation.Indexing%5EFeature.Accounts%5EFeature.Person%5EFeature.Demo%5EFeature.Teasers%5EFeature.Social%5EFeature.Search%5EFeature.PageContent%5EFeature.News%5EFeature.Navigation%5EFeature.Metadata%5EFeature.Media%5EFeature.Language%5EFeature.Identity%5EHabitat.Website
12.  Be productive!

###Gulp

The project is configured to run Gulp through the taskrunner in Visual Studio 2015. 

* The **Publish** tasks will publish all projects to the website location (see configuration below)
* The **Auto-Publish-Design** automatically publishes .css files when changed (Configure Sass compilation in Visual Studio)

###SMTP Settings:

Habitat project is using default Sitecore helper to send emails.
You need to set correct SMTP settings in Sitecore.config of your instance.

**NOTE: Is you are planning to use secure connection with your SMTP server you need to add following section to your web.config**
```xml
<system.net>
 <mailSettings>
   <smtp deliveryMethod="Network">
     <network enableSsl="true" />
   </smtp>
 </mailSettings>
</system.net>
```
