### [ Requirements ](#Requirements)
### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
#### [ IRepo ](#IRepo)
- [ Modify Directory.Build.props ](#Modify-Directory.Build.props)
- [ Run WebApi Wizard ](#Run-WebApi-Wizard)
- [ First page of the Wizard ](#First-page-of-the-Wizard)
- [ Second page of the Wizard ](#Second-page-of-the-Wizard)
- [ Third page of the Wizard ](#Third-page-of-the-Wizard)
- [ Fourth page of the Wizard ](#Fourth-page-of-the-Wizard)
- [ Fifth page of the Wizard ](#Fifth-page-of-the-Wizard)
- [ Modify again Directory.Build.props ](#Modify-again-Directory.Build.props)
#### [ Repo ](#Repo)
#### [ AbpManager ](#AbpManager)
#### [ IAbpService ](#IAbpService)
#### [ AbpService ](#AbpService)

### Requirements
- Before generating WebApi service the developer must define the set of View’s properties that 
  - will be used for filtering 
- and the set of View’s properties that 
  - will be used for sorting.
- choose which Webapi methods to generate (Add/Update/Delete/Select One/Select many) for the given view

### Steps required to accomplish the task

#### IRepo

##### Modify Directory.Build.props
Modify `Directory.Build.props`-file as follows and save:

````
<Project>
    <PropertyGroup>
        <DefineConstants>XXNOTMODELING</DefineConstants>
    </PropertyGroup>
</Project>
````

##### Run WebApi Wizard
- To Generate Web Api service
    - Run Visual Studio and Open `rupbes.firstapp` solution
    - Right Click `Phbk` of the `rupbes.firstapp.Domain.csproj`-project and select `WebApiServices Wizard` menu item to open the Wizard dialog

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki405s01.png)
</details>

#### First page of the Wizard
- On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be created. Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki405s02.png)
</details>

#### Second page of the Wizard
- On the second page of the Wizard we select DbContext that will be used to choose the entity for the View. Select `rupbes.firstapp.EntityFrameworkCore.csproj` and the `firstappDbContext` class using the drop-down lists. Click `Next`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki405s03.png)
</details>

#### Third page of the Wizard
- On the third page of the Wizard 
  - 1. select View  
  - 2. choose the props to be used for sorting and filtering
  - 3. choose WebApi methods to generate
  - 4. if to `generate localized typescript code`-CheckBox using `Angular i18n`
  - 5. Route Prefix
  - 6. choose `1 IRepositoty(Interface)`
- Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki405s04.png)
</details>

#### Fourth page of the Wizard
- On the Fourth page of the Wizard we choose `AbpSimpleRepositoryInterface.Core.cs.t4` T4-template to generate the code. Click `Next`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki405s05.png)
</details>


#### Fifth page of the Wizard
- On the Fifth  page of the Wizard click `Save`-button. Close the Wizard.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki405s06.png)
</details>

The `IPhbkPhoneTypeDtoRepo.cs` will be created in the `Phbk`-folder of the `rupbes.firstapp.Domain.csproj`-project


##### Modify again Directory.Build.props
Modify `Directory.Build.props`-file as follows and save:

````
<Project>
    <PropertyGroup>
        <DefineConstants>NOTMODELING</DefineConstants>
    </PropertyGroup>
</Project>
````

### Repo
- Repeat the steps as for IRepo with the following changes
  - **Add `Phbk`-folder** in the `rupbes.firstapp.EntityFrameworkCore.csproj`-project
  - **Right Click `Phbk` of the `rupbes.firstapp.EntityFrameworkCore.csproj`-project** and select `WebApiServices Wizard` menu item to open the Wizard dialog
  - On the third page of the Wizard choose **`2 Repositoty(Class)`**
  - On the fourth page of the Wizard we choose **AbpSimpleRepositoryClass.Core.cs.t4** T4-template to generate the code. Click Next-button.  
  - At the end: the **`PhbkPhoneTypeDtoRepo.cs`-file** will be created in the `Phbk`-folder of the **`rupbes.firstapp.EntityFrameworkCore.csproj`-project**

### Manager
DO NOT GENERATE Abp `3 Manager(Class)` class as we do not use it!!!

### IAbpService
- Repeat the steps as for IRepo with the following changes
  - **Right Click `Phbk` of the `rupbes.firstapp.Application.Contracts.csproj`-project** and select `WebApiServices Wizard` menu item to open the Wizard dialog
  - On the third page of the Wizard choose **`4 IAppService(Interface)`**
  - On the fourth page of the Wizard we choose **AbpAppServiceInterface.Core.cs.t4** T4-template to generate the code. Click Next-button.  
  - At the end: the **`IPhbkPhoneTypeDtoService.cs`-file** will be created in the `Phbk`-folder of the **`rupbes.firstapp.Application.Contracts.csproj`-project**

### AbpService
- Repeat the steps as for IRepo with the following changes
  - **Add `Phbk`-folder** in the `rupbes.firstapp.Application.csproj`-project
  - **Right Click `Phbk` of the `rupbes.firstapp.Application.csproj`-project** and select `WebApiServices Wizard` menu item to open the Wizard dialog
  - On the third page of the Wizard choose **`5 AppService(Class)`**
  - On the fourth page of the Wizard we choose **AbpAppServiceClass.Core.cs.t4** T4-template to generate the code. Click Next-button.  
  - At the end: the **`PhbkPhoneTypeDtoService.cs`-file** will be created in the `Phbk`-folder of the **`rupbes.firstapp.Application.csproj`-project**
- Open generated `PhbkPhoneTypeDtoService.cs`-file and follow the instructions at the beginning ogf the file

