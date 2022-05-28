#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Create the Helpers folder to LpPhBkControllers project ](#Create-the-Helpers-folder-to-LpPhBkControllers-project)
- [ Run JavasScripts Wizard ](#Run-JavasScripts-Wizard)
- [ First page of the Wizard ](#First-page-of-the-Wizard)
- [ Second page of the Wizard ](#Second-page-of-the-Wizard)
- [ Third page of the Wizard ](#Third-page-of-the-Wizard)
- [ Fourth page of the Wizard ](#Fourth-page-of-the-Wizard)
- [ Fifth page of the Wizard ](#Fifth-page-of-the-Wizard)
- [ Sixth page of the Wizard ](#Sixth-page-of-the-Wizard)
- [ Open generated file ](#Open-generated-file)
  - [ Find and replace ](#Find-and-replace)


## Notes
- Now we need the code, which updates **Lookup resource** database, i.e. we need the implementation of the Add, Update, Delete methods for the `LpdDivision`, `LprDivision01` and `LprDivision02` tables. 
  - with `01020-.lookupheper.cs`-Wizard's script we generate **Lookup resource** Helper Class which implements Add, Update, Delete methods.
- we have two Database contexts: `PhbkDbContext` and `LpPhbkDbContext`
  - `PhbkDbContext` must be used to generate generate **Lookup resource** Helper Class

## Steps required to accomplish the task

### Create the Helpers folder to LpPhBkControllers project
- with Visual Studio add `Helpers`-folder to LpPhBkControllers project
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki42s01.png)
</details>

### Run JavasScripts Wizard
- To generate helper class 
  - Run Visual Studio and Open PhonebookSolution solution
  - Right Click `Helpers` of the `LpPhBkControllers`-project and select `JavasScripts Wizard` menu item to open the Wizard dialog

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki42s02.png)
</details>

### First page of the Wizard
- On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be created. Click `Next`-button

### Second page of the Wizard
On the second page of the Wizard we select DbContext that will be used to choose the entity for the View. Select PhBkContext.csproj and the PhBkContext class using the drop-down lists. Click `Next`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki42s03.png)
</details>

### Third page of the Wizard
- On the third page of the Wizard 
  - select the View for which we need to generate the script
    - in our case we have selected `PhbkDivisionView`-View

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki42s04.png)
</details>

#### Fourth page of the Wizard
- On the Fourth page of the Wizard select `01020-.lookupheper.cs`-script type and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki42s05.png)
</details>

#### Fifth page of the Wizard
- On the Fifth page of the Wizard select `lookupheper.cs.t4`-script and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki42s06.png)
</details>

#### Sixth page of the Wizard
- On the Sixth page of the Wizard click `Save`-button. close the Wizard
- `phbk-division-view.lookupheper.cs`-file will be created.

#### Open generated file
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki42s07.png)
</details>


- We need to make modifications of the `phbk-division-view.lookupheper.cs`-file

##### Find and replace
  - replace the `using PhBkEntity.PhBk;`-line with the `using LpPhBkEntity.PhBk;`
  - replace the `using PhBkContext.PhBk;`-line with the `using LpPhBkContext.PhBk;`
  - replace the `PhbkDbContext db`-code with the code `LpPhbkDbContext db` in the `phbk-division-view.lookupheper.cs`-file

- **Note:** The **Lookup resource** Helper and Consumer Classes are the only two classes that need to be modified after generation. We can not use `LpPhbkDbContext` to generate `phbk-division-view.lookupheper.cs`-file. Without additional foreign keys, the Wizard will not be able to recognize the  group of tables as a **lookup resource**. To be recognizable as a **lookup resource**, `LprDivision01` and `LprDivision02` tables must have a foreign keys, which reference `PhbkDivision`-table. In addition `LprDivision02` must have a foreign key, which references `PhbkEnterprise`-table... In short, **find and replace**-approach is optimal.
