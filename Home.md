## "Download" AppsBuilder and Visual Studio Code (manual process)

1. Copy the folder SpringGlobal (**\\\br-not-0078\Software**) to your local drive (C:)
2. Execute the vsCode installation (C:\SpringGlobal\AppsBuilder\vscode\1.3.1)

## Setup your project
1. Open your mobile apps project folder and copy the contents of the folder templates (C:\SpringGlobal\AppsBuilder\templates) to your mobile project root folder 
2. Open Visual Studio Code and load you project (File -> Open Folder -> Your mobile project root folder)
3. Go to File -> Preferences -> Keyboard shortcuts and paste the following code:
`[`
`{`
       `"key": "ctrl+shift+b",    `
      `"command": "workbench.action.tasks.runTask" }`
`]`
4. Open the file serverDeploy.json and configure you environment settings
5. Press ctrl+shit+b and you should select one of the available build settings


## Important:
Do not forget to add/remove the files from you jsproj. (You will break the build if you forget it)

## FAQ:
1. AppsBuilder could not find my XSDs. What should I do?
A: Open Apps Studio and force a XSD download.

2. AppsBuilder thows an error "Duplicate functions... <check the error code>"
A: Please clean the bin folder inside your project source. Make sure that you do this after starting an Apps Studio Build.

3. XML is not showing intellisense
A: For now the vscode does not provide an built in xml intellisense. 

4. I´m missing a feature
A: Open a ticket, share you ideas and make a pull request :+1: 

5. I've found a bug. What should I do
A: First, please do a search in open issues to see if the issue or feature request has already been filed. If there is an issue add your comments to this issue. If not please open a new ticket, copy your current solution to a network path or upload it to a server and fill the details in the ticket.

6. I want to deploy an forms. What should I do?
A: You need to deploy it using Apps Studio
