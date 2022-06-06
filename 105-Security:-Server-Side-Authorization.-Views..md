#### [ Two aspects ](#Two-aspects)
#### [ Definition ](#Definition)

#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ aspnetmodelView ](#aspnetmodelView)
- [ aspnetroleView ](#aspnetroleView)
- [ aspnetrolemaskView ](#aspnetrolemaskView)
- [ aspnetuserView ](#aspnetuserView)
- [ aspnetusermaskView ](#aspnetusermaskView)
- [ aspnetuserpermsView ](#aspnetuserpermsView)
- [ aspnetuserrolesView ](#aspnetuserrolesView)

### Two aspects
Security has two aspects: Authentication and Authorization

## Definition
read [the following article as reminder](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Definition)

### Steps required to accomplish the task
- Before we start run "File explorer" and open the folder
  - `%appdata%`
- navigate to subfolder
  - `%appdata\Local\Microsoft\VisualStudio\17.0_05e4ae16\Extensions\bih0ep3d.wkk\Templates\ContextsToImport%`
    - **"17.0_05e4ae16" and "bih0ep3d.wkk"** folders were generated **dynamically** at installation time. **So in your case these will be other names!**
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s01.png)
</details>

- copy "aspnetchckdbcontext.json" file in a temporary place where it will be easy to open with "Open File"-Dialog
  - Suppose, it'll be "E:\Development"-folder
    - So, new file name with a path will be "E:\Development\aspnetchckdbcontext.json"
    - This file will be used in the next steps


#### aspnetmodelView
- right click `Auth`-folder of `PhBkViews.csproj`-project and run **ModelViews Wizard**
- On the first page click `Next`-button
- On the second page select
  - `PhBkContext.csproj`-project
  - `aspnetchckdbcontext`-DbContext

- On the third page select
  - `PhBkEntity.csproj`-project
  - `aspnetmodel`-Entity

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s02.png)
</details>

- On the fourth page 
  - click 'Import'-button
    - `Open file`-dialog will be shown
      - select **"E:\Development\aspnetchckdbcontext.json"**-file (we mentioned this file above)
      - click `Open`-button in the dialog
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s03.png)
</details>

- On the fourth page again
  - check `Select View`-Checkbox
  - select `aspnetmodelView` in the combo
  - click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s04.png)
</details>

- On the fifth page
  - the setting must be as shown below
  - Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s05.png)
</details>

- On the sixth page 
  - select `ViewModel.cs.t4`-script
  - click `Next`-button

- On the seventh page 
  - click `Save`-button
  - click `Next`-button

- On the eighth page 
  - select `ViewModelPage.cs.t4`-script
  - click `Next`-button

- On the ninth page   
  - click `Save`-button

#### aspnetroleView
- repeat the steps as those described for [ aspnetmodelView ](#aspnetmodelView)
- On the fifth page
  - the setting must be as follows
  - Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s06.png)
</details>

#### aspnetrolemaskView
- repeat the steps as those described for [ aspnetmodelView ](#aspnetmodelView)
- On the fifth page
  - the setting must be as follows
  - Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s07.png)
</details>


#### aspnetuserView
- repeat the steps as those described for [ aspnetmodelView ](#aspnetmodelView)
- On the fifth page
  - the setting must be as follows
  - Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s08.png)
</details>


#### aspnetusermaskView
- repeat the steps as those described for [ aspnetmodelView ](#aspnetmodelView)
- On the fifth page
  - the setting must be as follows
  - Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s09.png)
</details>


#### aspnetuserpermsView
- repeat the steps as those described for [ aspnetmodelView ](#aspnetmodelView)
- On the fifth page
  - the setting must be as follows
  - Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s10.png)
</details>


#### aspnetuserrolesView
- repeat the steps as those described for [ aspnetmodelView ](#aspnetmodelView)
- On the fifth page
  - the setting must be as follows
  - Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki105s11.png)
</details>
