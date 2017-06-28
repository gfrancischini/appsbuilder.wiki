# Welcome to the first release of Apps Builder for VS Code Extension

## What's in this extension
* Build Functions - This are functions relate to building the project
    * Build Apps Project (`F6`)
    * Clean bin folder
    * Build and Deploy Apps Project (`F7`)
    * Clean, Build and Deploy Apps Project
    * Deploy Apps Project
* Initalize Project - Project initalization (copy template files to solution folder)
    * Initialize Project
    * Force XSD Download
    * Force dts Download
* Quick Open File Functions 
    * Open Transpiled Javascript
    * Open XML Screen
    * Open Typescript Code Behind
    * Reveal in Explorer
* Each one of the commands list above are available on the command pallete (`Ctrl+Shift+P` or `Cmd+Shift+P` on Mac). 
Also, some of the commands are available on right click context menu (group Quick Open File Functions)
* mSeries Snippets
    * Right click on `Module` folder or inside module folder and select the command `Create new Template here`.
> Tip: Visit the VS Code documentation and learn more about the build in commands, tasks, extensions. [Documentation](https://code.visualstudio.com/Docs)

## Get up and running straight away
* Open your project folder
* Your project should already have the configuration files, if not skip to session #Initializing project
* Press (`Ctrl+Shift+P`) and type "Mobile Apps: Initialize Deploy Settings" -> A file called deploySettings.json will be created
* Press (`Ctrl+Shift+P`) and type "Mobile Apps: Configure Environment" -> Configure you enviroment there.
* Press (`F7`) to build and deploy your solution


## Initializing project
* Open your project folder
* Initialize the application by running the command palette by pressing (`Ctrl+Shift+P` or `Cmd+Shift+P` on Mac) and typing `Mobile Apps : Initialize Project`. This should create 4 files (projectSettings.json, tsconfig.json, deploySettings.json and ./.vscode/settings.json)
* Open you project folder and delete the bin folder inside MSeriesAppsTemplates (this is a Apps Studio Trash directory)
* Restart Visual Studio Code
* Press `Ctrl+P` and type `deploySettings.json`. Open the file and configure the server url and your credentials
* Press `Ctrl+P` and type `projectSettings.json`. Open the file and configure your mobile api version
* Press `F7` to Compile and Deploy the Application
* Do a sync on your device and your device and you wil be ready to use your just deployed Mobile App

## Debugging
* Press `Ctrl+P` and type `projectSettings.json`. Open the file and check that the configuration `project.debug` is true. If not, turn it true and recompile the app with a full clean and deploy (`Ctrl+Shift+P` and type `Mobile Apps : Clean And Deploy Project`)
* Press `F5` to start the debugging server. If its the first time a new launch configuration request will open. On the command palette select Apps Debug. Leave everything as is. Hit `F5` again.
* Set breakpoints in your code to debug your mobile app
* Connect the Android Client to the server by openning the application or tapping the Android Debug Notification 
* Find output from your extension in the debug console
* Use the debug console to evaluate expressions

## Requirements

* Node.js > 0.11
* Visual Studio Code > 1.3.0 - <a href="https://code.visualstudio.com/Download">https://code.visualstudio.com/Download</a>

## Extension Settings

This extension contributes the following settings (tsconfig.json, appsConfigs.json and serverDeloy.json):

* `project.mSeries.api`: project library version
* `project.mobile.source`: the path to source folder
* `project.debug`: debug mode on or off

**Note:** All path settings can be absolute or relative<br>
**Note:** You can also use variables `${keyName}`

## Run tests
* TODO : we need to think about a easy way to run tests, show it results.

## Missing Features
* XSD Download - For now you must download XSD using Apps Studio
* XSD Intellisense
* Mobile Logs Panel
* Release and Export App
* Forms Configuration 

## Bugs
* If you find any bugs issue a ticket at <a href="https://github.com/gfrancischini/appsbuilder/issues">https://github.com/gfrancischini/appsbuilder/issues</a>

## Are you missing a feature?
* Please open a ticket at <a href="https://github.com/gfrancischini/appsbuilder/issues">https://github.com/gfrancischini/appsbuilder/issues</a> and describe your needs. We will be glad to discuss it

## Release Notes

### 0.1.3
* Major breaking/refactoring (settings files changed) - Delete old files to continue
* Fix wrong classification of files (eg. Decimal.d.js)
* Add Environment screen configuration (Right click on deploySettings.json )
* Add commands to force xsd and dts download (command pallete or right click on xsd folder)
* Auto save files on compilation
* Fix bug that only show the deleted file to the server atfter the second deploy attempt
* Add plugin to fix .jsproj
* Fix bug deploying images (android and ios images)
* Add validation when node js isn't installed


### 0.1.2
* Fix a bug that allows to run the build simultaneously
* Add a message when the Project is Initialized
* Fix a bug that prevents the compilation of project inside folder with spaces in the path
* Fix a bug to not start server deploy when there isn't any modified files
* Fix a bug that do not delete files on server 
* Fix a bug on DuplicateFilesValidator
* XSD Download Plugin (add the tag "XSDDownload": "true" into fullbuild key at appsconfig.json)
* Fix Debugger class on Android and VSCode (new singleton called mDebugger)
* Fix Clean and Full Deploy not deploying the solution
* TSConfig.json Templates is installed now with isDebugMode off

### 0.1.1
* Bugs Fixes

### 0.1.0
* Initial release of the extension

