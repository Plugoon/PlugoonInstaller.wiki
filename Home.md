# Installation
Right now the installer only works inside of a c++ project. Your .Net Frameworks need to be up to date for your Unreal Version. Otherwise the installer won't compile

1. Go to [PlugoonInstaller Releases](https://github.com/Plugoon/PlugoonInstaller/releases) and download the newest matching version for your project.
2. Unzip it into your projects "Plugins" folder (create folder if needed)
3. Rename "PlugoonInstaller<version>" to "PlugoonInstaller"
4. Start your project (you need to recompile the first time). In the current unreal version (5.0.*) it's possible that an error shows up which asks you to compile the engine from the source. If the engine starts anyway don't worry about it.

# How to use Plugoon
## Open Installer
If the installation was successfully, you will find the installer in "Window->Plugoon Installer":

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/OpenPlugoon.png?raw=true)

Then you should see the installer login page:

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/PlugoonLogin.png?raw=true)

## Login
In the beta version you need to create an account to use Plugoon

## Store
Here you can find all Plugoon repositories.
Press install to install a plugin. 
Some plugins are very large and can take time to download depending on your internet connection.
Unreal will freeze while downloading the plugins. (Async loading will be implemented in later versions)
The Installer will install the plugins and all dependencies to this plugin.
You need to restart your project to use the plugins.
![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/PlugoonStore.png?raw=true)

## Installed Library
Here can you see an overview of all installed plugins.
Right now it's not possible to delete a plugin from the installer cause a plugin cant be deleted as long as its loaded.
If you want to delete a plugin you need to shut down your unreal project and delete the plugins manually from the projects plugins folder.
![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/PlugoonInstalled.png?raw=true)

## My Plugins
The "My Plugins" section is for developer who want to create their own plugins and add them to the installer.
Here you can manage your plugins.
[Learn More...](https://github.com/Plugoon/PlugoonInstaller/wiki/Create-Plugoon-Plugin)



