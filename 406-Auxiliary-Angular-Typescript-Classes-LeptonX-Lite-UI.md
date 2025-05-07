#### [ Notes ](#Notes)
#### [ Add angular App project to the solution ](#Add-angular-App-project-to-the-solution)
#### [ Steps required to accomplish the task](#Steps-required-to-accomplish-the-task)
- [ 00000 ContextLevelBatch ](#00000-ContextLevelBatch)
  - [ 00000 Run JavaScripts Wizard ](#00000-Run-JavaScripts-Wizard)
  - [ 00000 First page of the Wizard ](#00000-First-page-of-the-Wizard)
  - [ 00000 Second page of the Wizard ](#00000-Second-page-of-the-Wizard)
  - [ 00000 Third page of the Wizard ](#00000-Third-page-of-the-Wizard)
  - [ 00000 Fourth page of the Wizard ](#00000-Fourth-page-of-the-Wizard)
  - [ 00000 Batch Action Dialog ](#00000-Batch-Action-Dialog)
- [ 00010 AssetsFolderData ](#00010-AssetsFolderData)
  - [ 00010 Run JavaScripts Wizard ](#00010-Run-JavaScripts-Wizard)

### Notes
- Before creating angular typescript classes for the very first View, all auxiliary interfaces, services, components and modules must be in place and ready for use.
- It’s time to note that the order of generated classes is extremely important. For instance, @Component() references “html” and “css” files. So, “html” and “css” must be generated first.
- The second point relates to script types. All scripts are divided into two large sets:
    - The first one consists of the context level scripts. These scripts are used to generate interfaces, classes, services that are used across the Views and application level components. 
    - The second set consists of the View level scripts. They are scripts that are used to generate the code for the given view. For instance, Edit form for one View is not applicable for another one because of captions, validations and so on.
- These two large sets are organized as follows:
    - Scripts with a range of 00000-00999 are context level scripts.
    - Scripts with a range of 01000-99999 are view level scripts

### Add angular App project to the solution
- Run Visual Studio 2022 and open `rupbes.firstapp`
- Add `Client` solution folder
- right click `Client`-folder and choose `Add/Existing Web Site`-menu item
- In `Add existing Web site`-dialog choose `E:\development\rupbes.firstapp\angular\src`-folder
  - DO NOT choose `E:\development\rupbes.firstapp\angular`-folder

### Steps required to accomplish the task
#### 00000 Run JavaScripts Wizard
- To Generate Typescript files
    - Run Visual Studio and Open “PhonebookSolution” solution
    - Right Click `app`-folder of the `Client\src`-folder that was created by “Add/Existing Web Site”-command. 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki406s01.png)
</details>

#### 00000 First page of the Wizard
- On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be created. Click `Next`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki406s02.png)
</details>

#### 00000 Second page of the Wizard
- On the second page of the Wizard we select DbContext that will be used to choose the entity for the View. Select `rupbes.firstapp.EntityFrameworkCore.csproj` and the `firstappDbContext` class using the drop-down lists. Click `Next`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki406s03.png)
</details>


#### 00000 Third page of the Wizard
- On the third page of the Wizard 
  - 1. select ==Context==  
  - 2. if to `generate localized typescript code`-CheckBox using `Angular i18n`
- Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki406s04.png)
</details>

#### 00000 Fourth page of the Wizard
- On the Fourth page of the Wizard click `Batch processing`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki406s05.png)
</details>

#### 00000 Batch Action Dialog
- On the `Batch Action Dialog` of the Wizard 
  - choose `00000-ContextLevelBatch.json`-batch script
  - click `Start`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki406s06.png)
</details>

- After `00000-ContextLevelBatch.json`-script completed
  - Close `Batch Action Dialog`
  - Close Wizard form

### 00010 AssetsFolderData
##### 00010 Run JavaScripts Wizard
- To Generate Typescript files
    - Run Visual Studio and Open “rupbes.firstapp” solution
    - Right Click “Client\src”-project that was created by “Add/Existing Web Site”-command. 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki406s07.png)
</details>

- Repeat the steps as for `00000 ContextLevelBatch` until `00000 Batch Action Dialog`. 
- On the `Batch Action Dialog` of the Wizard 
  - choose `00010-AssetsFolderData.json`-batch script
  - click `Start`-button.



