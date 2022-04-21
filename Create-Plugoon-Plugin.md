Follow these steps to create your own Plugoon plugin.
(Right now it's only possible to create public plugins. Private plugins will be implemented soon.)

# Create Unreal Plugin
1. Open Plugins Menu

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/OpenPluginFolder.png?raw=true)


2. Press Add Plugin

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/AddPlugin.png?raw=true)


3. Select a template (Select content only if you want to create a blueprint only project)
4. Give your plugin a name
5. Hit "Create Plugin"

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/CreatePlugin.png?raw=true)

After that you should see a new Plugin Folder in your Content Browser.
Add your plugin content here.

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/PluginsFolder.png?raw=true)

# Upload to GitHub
Plugoon only supports GitHub right now. (Other platforms may follow...)
1. Go to your Github Account. [GitHub](https://github.com/) (Create one if you don't have one. It's free)
2. Create a new Repo on Github. Make sure its public.

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/GitHubCreateRepo.png?raw=true)
![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/GitHubCreateRepo2.png?raw=true)

After creating your repository your page should look like this:

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/GitHubCmd.png?raw=true)

Keep the browser open, you will need it in [Create Release](https://github.com/Plugoon/PlugoonInstaller/wiki/Create-Plugoon-Plugin#create-release).

## Create a local repository
1. You need to have [Git](https://git-scm.com/) installed to do this. If your Plugin has big files you'll also need [Git LFS](https://git-lfs.github.com/).

2. Copy this code snippet:
```
git init
git add -A
git commit -m "init"
git branch -M main
git remote add origin git@github.com:Veelos/MyAwesomePlugin.git
git push -u origin main
```

3. Open the git console in your plugin folder and paste the code snippet (right click into the console and paste). Don't forget to hit enter to pass in the last command before you close the console.

# Create Release
1. Reload your repository page from [Upload to GitHub](https://github.com/Plugoon/PlugoonInstaller/wiki/Create-Plugoon-Plugin/_edit#upload-to-github)
2. Go to tags

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/CreateTag.png)

3. Create a new release

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/CreateTag2.png)

4. Under "choose tag" write your tag name and select "+ Create new tag"

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/CreateTag3.png)

5. Fill in your release information and hit "Publish release"

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/CreateTag4.png)

After that you should be redirected to your release page. Keep this open. You will need it in the next step.

# Add Release to Plugoon
1. Go to "MyPlugins" and press the "Create Repo" button

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/PlugoonAddRelease1.png)

2. Fill in your repo information and hit "Add" (The window won't close after you hit "add", you need to close it manually)

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/PlugoonAddRelease2.png)

3. Select your created Repo and hit the "Add Package" button

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/PlugoonAddRelease3.png)

4. Fill in the needed information and hit the "Add" button. (Close Window manually)
In the URL use the zip file path from the GitHub release.
The installer will track other installed Plugoon Plugins. You can add these plugins as dependencies if your plugin is based on another Plugoon plugin.

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/PlugoonAddRelease4.png)

The Package is now created and will show up in the store

![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/PlugoonAddRelease5.png)
![](https://github.com/Veelos/ImageHoster/blob/master/Plugoon/Install/CreatePlugoonPlugin/PlugoonAddRelease6.png)




