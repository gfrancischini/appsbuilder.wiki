## "Download" AppsBuilder and Visual Studio Code (manual process)

1. Copy the folder Software (**https://drive.google.com/drive/folders/0ByUszLhlRZthZEFMVDZsRE1vcDQ?usp=sharing**) to your machine
2. Download VSCode (https://code.visualstudio.com)

## Installing all extensions
1. Go to the Extensions Windows (Ctrl+Shift+X)
2. Click on the button ... and then click on Install from vsix
3. Select the file vscode-apps-builder-extension-0.1.3 (**\\\br-not-0078\Software**)
4. Click on the button ... and then click on Install from vsix
5. Select the file vscode-apps-debug-extension-0.1.0 (**\\\br-not-0078\Software**)
6. Click on the button ... and then click on Install from vsix
7. Select the file xml-language-client-0.0.4 (**\\\br-not-0078\Software**)
8. Restart the IDE


## Setup your project
[Setup](https://github.com/gfrancischini/appsbuilder/wiki/Welcome-to-the-first-release-of-Apps-Builder-for-VS-Code-Extension)


## FAQ:
2. AppsBuilder thows an error "Duplicate functions... "
A: Please clean the bin folder inside your project source. Make sure that you do this after starting an Apps Studio Build.

4. I´m missing a feature
A: Please, file an issue, share your ideas and make a pull request :+1: 

5. I've found a bug. What should I do?
A: First, please do a search in open issues to see if the issue or feature request has already been filed. If there is an issue add your comments to this issue. If not please open a new ticket, copy your current solution to a network path or upload it to a server and fill the details in the ticket.

6. I want to deploy a forms. What should I do?
A: You need to deploy it using Apps Studio

7. error TS2304: Cannot find name 'Debugger'.
A: Be sure  that you are using an mSeries.d.ts > 7.28.2. If not, disable debug function at projectSettings.json ("project.debug": false)

8. mSeriesAppsTemplates\Modules\xml(1,1): error XML001: Deploy error - XML file "" has code attribute different than file name.
A: Make sure that the file name and code attribute are the same.

## Important
Do not forget to add/remove the files from you jsproj. (You will break the build if you forget it). With the newest version this is automatically updated!
