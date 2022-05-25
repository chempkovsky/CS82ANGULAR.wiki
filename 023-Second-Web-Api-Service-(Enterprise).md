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
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/011-First-Web-Api-Service-(PhoneType)#Run-ModelViews-Wizard)

#### First page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/011-First-Web-Api-Service-(PhoneType)#first-page-of-the-wizard)

#### Second page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/011-First-Web-Api-Service-(PhoneType)#second-page-of-the-wizard)

#### Third page of the Wizard
- On the third page of the Wizard 
  - 1. select View  
  - 2. choose the props to be used for sorting and filtering
  - 3. choose WebApi methods to generate
  - 4. if to `generate localized typescript code`-CheckBox using `Angular i18n`
- Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki23s01.png)
</details>

#### Fourth page of the Wizard
- On the Fourth page of the Wizard we choose `DefaultWebApiService.Core.cs.t4` T4-template to generate the code. Click `Next`-button.

#### Fifth page of the Wizard
- repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/011-First-Web-Api-Service-(PhoneType)#fifth-page-of-the-wizard)

The `PhbkEnterpriseViewWebApiController.cs` will be created in the `Controllers`-folder of the `PhBkWebApp.csproj`-project

