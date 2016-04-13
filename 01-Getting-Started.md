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

1. **Clone** this repository to your local file system.
2. *(optional)* Configuring your settings if you are using other settings than default:  
    * The default settings for Habitat are 
        * URL: **http://habitat.local/** 
        * Location: **C:\Websites\Habitat.local\**     
    * To change the standard location of source, website files and website URL modify the following files: 
        * /Solution Items/z.Habitat.DevSettings.config
        * /Solution Items/gulp-config.js  
        * /Solution Items/publishsettings.targets
3. Set up a clean Sitecore install with the settings from the previous step
    * We recommend using [Sitecore Instance Manager](https://marketplace.sitecore.net/Modules/S/Sitecore_Instance_Manager.aspx) for the install .
    * Please note that the Sitecore executable installer does not support periods in the domain name and therefore if you are installing using this, please change the default domain (see step 2).
    * Habitat requires:
        * **Sitecore 8.1 Update-1** in Experience Platform or [Experience Management](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/experience_management/experience_management_an_overview) mode
        * **Webforms for Marketers** module
4. Restore Node modules
    * Make sure you have the version 4+ of node.js [Download here](https://nodejs.org/)
    * In an administrator command-line run **'npm install'** in the root of repository.
5. Build and publish the solution
    * Open an administrator command-line and run **'gulp'** in the root of repository.
    * Alternately: 
        * Open the **Visual Studio 2015** Task Runner Explorer (View | Other Windows | Task Runner Explorer).
        * Switch the "Solution 'Habitat'"
        * Run the "default" task


####Configuring multiple sites
Habitat contains a Demo website for starting off demo scenarios on external pages. In order to configure this site, you need to configure your IIS and hosts file. 
[@jflh](https://twitter.com/jflh) has a [blog post with the details](http://jflh.ca/2016-01-11-configuring-demo-habitat-local/).

###Gulp

The project is configured to run Gulp through the command line or using the Task Runner Explorer in Visual Studio 2015. 

In the initial installation running the **default** task will execute all the configuration and building tasks for the solution. If for some reason the set up fail, it is possible to run the install tasks one by one:
* **01-Copy-Sitecore-Lib** will copy the assemblies from the Sitecore website to the solution
* **02-Nuget-Restore** restores the Nuget packages used by all projects in the solution
* **03-Publish-All-Projects** builds and publishes all the Visual Studio projects to the Sitecore website in the right order
* **04-Apply-Xml-Transform** makes the needed changes to the web.config in the Sitecore website
* **05-Sync-Unicorn** runs a complete synchronization of Unicorn for all projects in the right order

#### Helper tasks

* The **Auto-Publish-[...]** tasks helps by automatically publishing files on the fly.
    * The **Auto-Publish-Css** automatically publishes .css files when changed (Configure Sass compilation in Visual Studio)
    * The **Auto-Publish-Assemblies** task publishes assemblies as they are built using the standard Visual Studio build process
    * The **Auto-Publish-Views** task publishes .cshtml files when they are change.
* The **Publish-[...]** tasks helps you by manually publishing different types of files or project types to your website.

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