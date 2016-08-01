## "Download" AppsBuilder and Visual Studio Code (manual process)

1. Copy the folder Software (**\\\br-not-0078\Software**) to your machine
2. Execute the vsCode installation (Software\vscode\1.3.1)
3. Open vsCode, go to menu Open File and open the both extension in folder Software\Extensions


## Setup your project
[Setup](https://github.com/gfrancischini/appsbuilder/wiki/Welcome-to-the-first-release-of-Apps-Builder-for-VS-Code-Extension)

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

6. I want to deploy a forms. What should I do?
A: You need to deploy it using Apps Studio

7. error TS2304: Cannot find name 'Debugger'.
A: Be sure  that you are using an mSeries.d.ts > 7.28.2. If not disable debug function at tsconfig.json ("isDebugMode": false)