#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Web Api Services for Modeling repo ](#Web-Api-Services-for-Modeling-repo)
  - [ Reset Directory Build props file ](#Reset-Directory-Build-props-file)
  - [ Web Api Services for modeling LpdDivision ](#Web-Api-Services-for-modeling-LpdDivision)
    - [ Run WebApi Wizard for modeling LpdDivision ](#Run-WebApi-Wizard-for-modeling-LpdDivision)
    - [ First page of the Wizard for modeling LpdDivision ](#First-page-of-the-Wizard-for-modeling-LpdDivision)
    - [ Second page of the Wizard for modeling LpdDivision ](#Second-page-of-the-Wizard-for-modeling-LpdDivision)
    - [ Third page of the Wizard for modeling LpdDivision ](#Third-page-of-the-Wizard-for-modeling-LpdDivision)
    - [ Fourth page of the Wizard for modeling LpdDivision ](#Fourth-page-of-the-Wizard-for-modeling-LpdDivision)
    - [ Fifth page of the Wizard for modeling LpdDivision ](#Fifth-page-of-the-Wizard-for-modeling-LpdDivision)
  - [ Web Api Services for modeling LprDivision01View ](#Web-Api-Services-for-modeling-LprDivision01View)
    - [ Third page of the Wizard for modeling LprDivision01View ](#Third-page-of-the-Wizard-for-modeling-LprDivision01View)
    - [ Fourth page of the Wizard for modeling LprDivision01View ](#Fourth-page-of-the-Wizard-for-modeling-LprDivision01View)
    - [ Fifth page of the Wizard for modeling LprDivision01View ](#Fifth-page-of-the-Wizard-for-modeling-LprDivision01View)
  - [ Web Api Services for modeling LprDivision02View ](#Web-Api-Services-for-modeling-LprDivision02View)
    - [ Third page of the Wizard for modeling LprDivision02View ](#Third-page-of-the-Wizard-for-modeling-LprDivision02View)
    - [ Fourth page of the Wizard for modeling LprDivision02View ](#Fourth-page-of-the-Wizard-for-modeling-LprDivision02View)
    - [ Fifth page of the Wizard for modeling LprDivision02View ](#Fifth-page-of-the-Wizard-for-modeling-LprDivision02View)
  - [ Reset Directory Build props file again ](#Reset-Directory-Build-props-file-again)
- [ Web Api Services for production ](#Web-Api-Services-for-production)
  - [ Web Api Services for LpdDivision ](#Web-Api-Services-for-LpdDivision)
    - [ Run WebApi Wizard for LpdDivision ](#Run-WebApi-Wizard-for-LpdDivision)
    - [ First page of the Wizard for LpdDivision ](#First-page-of-the-Wizard-for-LpdDivision)
    - [ Second page of the Wizard for LpdDivision ](#Second-page-of-the-Wizard-for-LpdDivision)
    - [ Other pages for LpdDivision ](#Other-pages-for-LpdDivision)
  - [ Web Api Services for LprDivision01View ](#Web-Api-Services-for-LprDivision01View)
  - [ Web Api Services for LprDivision02View ](#Web-Api-Services-for-LprDivision02View)

## Notes
- We need to generate each Web Api service twice. The first time is for modeling. (The `Wizard's repo` for `PhbkDbContext` will be updated). The second time is for production. (The `Wizard's repo` for `LpPhbkDbContext` will be updated). We can not copy/paste from one repo to another. Entities declared for `PhbkDbContext`-repo differ from those which are defined for `LpPhbkDbContext`-repo. Some foreign keys for entities of `LpPhbkDbContext`-repo were removed. 

## Steps required to accomplish the task
### Web Api Services for Modeling repo
#### Reset Directory Build props file
- Before we start, open `Directory.Build.props`-file and modify it as follows:
````xml
<Project>
    <PropertyGroup>
        <DefineConstants>MODELING</DefineConstants>
    </PropertyGroup>
</Project>
````
- save the `Directory.Build.props`-file
- rebuild `PhBkContext`-project

#### Web Api Services for modeling LpdDivision

##### Run WebApi Wizard for modeling LpdDivision
- To Generate Web Api service
  - Run Visual Studio and Open PhonebookSolution solution
  - Right Click Controllers of the LpPhBkControllers-project and select WebApiServices Wizard menu item to open the Wizard dialog

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki41s01.png)
</details>
  
##### First page of the Wizard for modeling LpdDivision
- On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be created. Click `Next`-button

##### Second page of the Wizard for modeling LpdDivision
On the second page of the Wizard we select DbContext that will be used to choose the entity for the View. Select PhBkContext.csproj and the PhBkContext class using the drop-down lists. Click `Next`-button.

##### Third page of the Wizard for modeling LpdDivision
- On the third page of the Wizard 
  - 1. select View  
  - 2. choose the props to be used for sorting and filtering
  - 3. choose WebApi methods to generate
  - 4. if to `generate localized typescript code`-CheckBox using `Angular i18n`
- Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki41s02.png)
</details>

#### Fourth page of the Wizard for modeling LpdDivision
- On the Fourth page of the Wizard we choose `DefaultWebApiService.Core.cs.t4` T4-template to generate the code. Click `Next`-button.

#### Fifth page of the Wizard for modeling LpdDivision
- repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/011-First-Web-Api-Service-(PhoneType)#fifth-page-of-the-wizard)
The `LpdDivisionViewWebApiController.cs` will be created in the Controllers-folder of the `LpPhBkControllers.csproj`-project

#### Web Api Services for modeling LprDivision01View
- repeat the steps described in the [ Web Api Services for modeling LpdDivision ](#Web-Api-Services-for-modeling-LpdDivision) until third page
##### Third page of the Wizard for modeling LprDivision01View
- On the third page of the Wizard 
  - 1. select View  
  - 2. choose the props to be used for sorting and filtering
  - 3. choose WebApi methods to generate
  - 4. if to `generate localized typescript code`-CheckBox using `Angular i18n`
- Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki41s03.png)
</details>

#### Fourth page of the Wizard for modeling LprDivision01View
- On the Fourth page of the Wizard we choose `DefaultWebApiService.Core.cs.t4` T4-template to generate the code. Click `Next`-button.

#### Fifth page of the Wizard for modeling LprDivision01View
- repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/011-First-Web-Api-Service-(PhoneType)#fifth-page-of-the-wizard)
The `LprDivision01ViewWebApiController.cs` will be created in the Controllers-folder of the `LpPhBkControllers.csproj`-project

#### Web Api Services for modeling LprDivision02View
- repeat the steps described in the [ Web Api Services for modeling LpdDivision ](#Web-Api-Services-for-modeling-LpdDivision) until third page
##### Third page of the Wizard for modeling LprDivision02View
- On the third page of the Wizard 
  - 1. select View  
  - 2. choose the props to be used for sorting and filtering
  - 3. choose WebApi methods to generate
  - 4. if to `generate localized typescript code`-CheckBox using `Angular i18n`
- Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki41s04.png)
</details>

#### Fourth page of the Wizard for modeling LprDivision02View
- On the Fourth page of the Wizard we choose `DefaultWebApiService.Core.cs.t4` T4-template to generate the code. Click `Next`-button.

#### Fifth page of the Wizard for modeling LprDivision02View
- repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/011-First-Web-Api-Service-(PhoneType)#fifth-page-of-the-wizard)
The `LprDivision02ViewWebApiController.cs` will be created in the Controllers-folder of the `LpPhBkControllers.csproj`-project

#### Reset Directory Build props file again
- Open `Directory.Build.props`-file and modify it as follows:
````xml
<Project>
    <PropertyGroup>
        <DefineConstants>NOTMODELING</DefineConstants>
    </PropertyGroup>
</Project>
````
- save the `Directory.Build.props`-file
- rebuild `PhBkContext`-project

### Web Api Services for production
#### Web Api Services for LpdDivision
##### Run WebApi Wizard for LpdDivision
- repeat the steps described in the [ Run WebApi Wizard for modeling LpdDivision ](#Run-WebApi-Wizard-for-modeling-LpdDivision)
##### First page of the Wizard for LpdDivision
- repeat the steps described in the [ First page of the Wizard for modeling LpdDivision ](#First-page-of-the-Wizard-for-modeling-LpdDivision)
##### Second page of the Wizard for LpdDivision
On the second page of the Wizard we select DbContext that will be used to choose the entity for the View. Select `LpPhBkContext.csproj` and the LpPhbkDbContext class using the drop-down lists. Click `Next`-button.

##### Other pages for LpdDivision
- The View defined for the `PhbkDbContext` and the View defined for the `LpPhBkContext` are identical
  - As a result, other pages of the Wizard will be the same as for modeling LpdDivision.

#### Web Api Services for LprDivision01View
- repeat the steps described in the [ Web Api Services for LpdDivision ](#Web-Api-Services-for-LpdDivision) until third page.
- starting the from third page repeat other steps described in the [ Web Api Services for modeling LprDivision01View ](#Web-Api-Services-for-modeling-LprDivision01View).

#### Web Api Services for LprDivision02View
- repeat the steps described in the [ Web Api Services for LpdDivision ](#Web-Api-Services-for-LpdDivision) until third page.
- starting from the third page repeat other steps described in the [ Web Api Services for modeling LprDivision02View ](#Web-Api-Services-for-modeling-LprDivision02View).
