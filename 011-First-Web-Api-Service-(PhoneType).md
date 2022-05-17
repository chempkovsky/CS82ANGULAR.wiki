#### [ Requirements ](#Requirements)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Run ModelViews Wizard ](#Run-ModelViews-Wizard)
- [ First page of the Wizard ](#First-page-of-the-Wizard)
- [ Second page of the Wizard ](#Second-page-of-the-Wizard)
- [ Third page of the Wizard ](#Third-page-of-the-Wizard)
- [ Fourth page of the Wizard ](#Fourth-page-of-the-Wizard)
- [ Fifth page of the Wizard ](#Fifth-page-of-the-Wizard)

#### Requirements
- Before generating WebApi service the developer must define the set of View’s properties that 
  - will be used for filtering 
- and the set of View’s properties that 
  - will be used for sorting.
- choose which Webapi methods to generate (Add/Update/Delete/Select One/Select many) for the given view

#### Steps required to accomplish the task

##### Run ModelViews Wizard
- To Generate Web Api service
    - Run Visual Studio and Open “PhonebookSolution” solution
    - Right Click “Controllers” of the “PhBkWebApp”-project and select “WebApiServices Wizard” menu item to open the Wizard dialog

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki11s01.png)
</details>

#### First page of the Wizard
- On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be created. Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki11s02.png)
</details>

#### Second page of the Wizard
- On the second page of the Wizard we select DbContext that will be used to choose the entity for the View. Select PhBkContext.csproj and the PhBkContext class using the drop-down lists. Click `Next`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki11s03.png)
</details>

#### Third page of the Wizard
- On the third page of the Wizard 
  - 1. select Entity for the View. 
  - 2. choose the props to be used for sorting and filtering
  - 3. WebApi methods to generate
  - 4. if to `generate localized typescript code`-CheckBox using `Angular i18n`
- Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki11s04.png)
</details>

#### Fourth page of the Wizard
- On the Fourth page of the Wizard we choose `DefaultWebApiService.Core.cs.t4` T4-template to generate the code. Click `Next`-button.

#### Fifth page of the Wizard
- On the Fifth  page of the Wizard click `Save`-button. Close the Wizard.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki11s05.png)
</details>

The `PhbkPhoneTypeViewWebApiController.cs` will be created in the `Controllers`-folder of the `PhBkWebApp.csproj`-project
