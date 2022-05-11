### How To Install
- Using the browser, go to the URL https://github.com/chempkovsky/CS82ANGULAR/releases
- Click CS82ANGULAR.vsix
- After loading double click the file and follow the instructions
### How To Uninstall
- Run Visual Studio 2022
- Select menu item
- Extensions/Manage Extensions
- In the left panel of the dialog click installed
- In the middle pane of the dialog, find CS82ANGULAR
- Click Uninstall
- Close Visual Studio and follow the instructions
### How to find all generator scripts
- Run File explorer and go to
- %AppData%\Local\Microsoft\VisualStudio
- In the folder above it must be subfolder with a strange name. Something like this
- “16.0_5e517fbc”
- In this folder it must be subfolder with a name
- “Extensions”
- In the “Extensions” it must be subfolder with a strange name. Something like this
- “5f22nzfd.chk”
- In the last subfolder it must be the file
- CS82ANGULAR.dll
- In the folder with CS82ANGULAR.dll it must be “Templates”-folder. This is the place for all the T4-scripts
- To make your script available for Wizards add subfolders and files in the “Templates”-folder