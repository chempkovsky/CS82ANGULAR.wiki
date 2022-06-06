#### [ Two aspects ](#Two-aspects)
#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Entities ](#Entities)
  - [ Run JavaScript Wizard for Entities ](#Run-JavaScript-Wizard-for-Entities)
  - [ First page for Entities ](#First-page-for-Entities)
  - [ Second page for Entities ](#Second-page-for-Entities)
  - [ Third page for Entities ](#Third-page-for-Entities)
  - [ Fourth page for Entities ](#Fourth-page-for-Entities)
  - [ Batch Actions Dialog for Entities ](#Batch-Actions-Dialog-for-Entities)
- [ Dbcontext ](#Dbcontext)
  - [ Run JavaScript Wizard for Dbcontext ](#Run-JavaScript-Wizard-for-Dbcontext)
  - [ First page for Dbcontext ](#First-page-for-Dbcontext)
  - [ Second page for Dbcontext ](#Second-page-for-Dbcontext)
  - [ Third page for Dbcontext ](#Third-page-for-Dbcontext)
  - [ Fourth page for Dbcontext ](#Fourth-page-for-Dbcontext)
  - [ Batch Actions Dialog for Dbcontext ](#Batch-Actions-Dialog-for-Dbcontext)


## Two aspects
Security has two aspects: Authentication and Authorization

## Notes
- In the [article 103](https://github.com/chempkovsky/CS82ANGULAR/wiki/103-Security:-Authorization.-Server-Side.) we mentioned permission storage. 
  - Except that, we need the User interface for managing user data. To generate the Typescript classes we need the [View](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#definition) declarations. 
    - Again, we can define Views only after declaring Entities and DBContext. 
    - Thus, before creating views, we need a temporary explicit declaration of some entities defined by Microsoft `IdentityDbContext`. After generating the Views we must delete temporary entities. 
    - Another aspect is permission storage entities. Some of permission storage entities must reference `role`-entity to persist (permission bitmask, role) pairs. 
- As a result, we need to generate Entities and DBContext twice.
  - first time, for modeling
  - second time, for production
- In this article we will show how to generate Entities and DBContext for modeling.
  - Next time, after creating the code for the Views, we will regenerate the Entities and DBContext for production.

## Steps required to accomplish the task
### Entities
#### Run JavaScript Wizard for Entities
 - right click `Auth`-folder of the `PhBkEntity.csproj`-project
   - select `JavaScript Wizard`-menu item

#### First page for Entities
- click `Next`-button on the first page

#### Second page for Entities
- Select `PhbkContext`-project and `PhbkDbContext`-context and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s01.png)
</details>

#### Third page for Entities
- Select `==Context==` and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s03.png)
</details>

#### Fourth page for Entities
- Click `Batch processing`-button
  - `Batch Actions`-dialog will be shown

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s04.png)
</details>

#### Batch Actions Dialog for Entities
- select `00040-AspNetEntitiesDev.json`- batch script and click start
  - four files will be created
- close dialog and close the Wizard
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki104s01.png)
</details>

### Dbcontext

#### Run JavaScript Wizard for Dbcontext
 - right click `Auth`-folder of the `PhBkContext.csproj`-project
   - select `JavaScript Wizard`-menu item

#### First page for Dbcontext
- click `Next`-button on the first page

#### Second page for Dbcontext
- Select `PhbkContext`-project and `PhbkDbContext`-context and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s01.png)
</details>

#### Third page for Dbcontext
- Select `==Context==` and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s03.png)
</details>

#### Fourth page for Dbcontext
- Click `Batch processing`-button
  - `Batch Actions`-dialog will be shown

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s04.png)
</details>

#### Batch Actions Dialog for Dbcontext
- select `00050-AspNetDbContextDev.json`- batch script and click start
  - four files will be created
- close dialog and close the Wizard
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki104s02.png)
</details>
