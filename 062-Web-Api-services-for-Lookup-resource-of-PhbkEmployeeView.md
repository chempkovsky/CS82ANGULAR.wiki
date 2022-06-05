#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Web Api Services for Modeling repo ](#Web-Api-Services-for-Modeling-repo)
  - [ Web Api Service for LpdEmpLastNameView ](#Web-Api-Service-for-LpdEmpLastNameView)
  - [ Web Api Service for LpdEmpFirstNameView ](#Web-Api-Service-for-LpdEmpFirstNameView)
  - [ Web Api Service for LpdEmpSecondNameView ](#Web-Api-Service-for-LpdEmpSecondNameView)
  - [ Web Api Service for LprEmployee01View ](#Web-Api-Service-for-LprEmployee01View)
  - [ Web Api Service for LprEmployee02View ](#Web-Api-Service-for-LprEmployee02View)
- [ Web Api Services for production ](#Web-Api-Services-for-production)
  - [ Web Api Service for production LpdEmpLastNameView ](#Web-Api-Service-for-production-LpdEmpLastNameView)
  - [ Web Api Service for production LpdEmpFirstNameView ](#Web-Api-Service-for-production-LpdEmpFirstNameView)
  - [ Web Api Service for production LpdEmpSecondNameView ](#Web-Api-Service-for-production-LpdEmpSecondNameView)
  - [ Web Api Service for production LprEmployee01View ](#Web-Api-Service-for-production-LprEmployee01View)
  - [ Web Api Service for production LprEmployee02View ](#Web-Api-Service-for-production-LprEmployee02View)

## Notes
- We need to generate each Web Api service twice. The first time is for modeling. (The `Wizard's repo` for `PhbkDbContext` will be updated). The second time is for production. (The `Wizard's repo` for `LpEmpPhBkContext` will be updated). We can not copy/paste from one repo to another. Entities declared for `PhbkDbContext`-repo differ from those which are defined for `LpEmpPhBkContext`-repo. Some foreign keys for entities of `LpEmpPhBkContext`-repo were removed. 

## Steps required to accomplish the task
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView).

### Web Api Services for Modeling repo
- `LpPhBkControllers` is a destination project
  - `Controllers` is a destination folder
- `PhBkContext`- is a repo Dbcontext to generate the classes
- `DefaultWebApiService.Core.cs.t4` is a t4 script

#### Web Api Service for LpdEmpLastNameView
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LpdDivision](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lpddivision)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki62s01.png)
</details>

#### Web Api Service for LpdEmpFirstNameView
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LpdDivision](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lpddivision)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki62s02.png)
</details>

#### Web Api Service for LpdEmpSecondNameView
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LpdDivision](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lpddivision)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki62s03.png)
</details>

#### Web Api Service for LprEmployee01View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lprdivision01view)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki62s04.png)
</details>

#### Web Api Service for LprEmployee02View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision02View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lprdivision02view)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki62s05.png)
</details>

### Web Api Services for production
- `LpPhBkControllers` is a destination project
  - `Controllers` is a destination folder
- `LpEmpPhBkContext`- is a repo Dbcontext to generate the classes
- `DefaultWebApiService.Core.cs.t4` is a t4 script


#### Web Api Service for production LpdEmpLastNameView
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LpdDivision](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#Web-Api-Services-for-LpdDivision)
- the settings are as for [ Web Api Service of LpdEmpLastNameView ](#Web-Api-Service-for-LpdEmpLastNameView)

#### Web Api Service for production LpdEmpFirstNameView
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LpdDivision](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#Web-Api-Services-for-LpdDivision)
- the settings are as for [ Web Api Service for LpdEmpFirstNameView ](#Web-Api-Service-for-LpdEmpFirstNameView)

#### Web Api Service for production LpdEmpSecondNameView
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LpdDivision](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#Web-Api-Services-for-LpdDivision)
- the settings are as for [ Web Api Service for LpdEmpSecondNameView ](#Web-Api-Service-for-LpdEmpSecondNameView)

#### Web Api Service for production LprEmployee01View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-lprdivision01view)
- the settings are as for [ Web Api Service for LprEmployee01View ](#Web-Api-Service-for-LprEmployee01View)

#### Web Api Service for production LprEmployee02View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision02View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-lprdivision02view)
- the settings are as for [ Web Api Service for LprEmployee02View ](#Web-Api-Service-for-LprEmployee02View)
