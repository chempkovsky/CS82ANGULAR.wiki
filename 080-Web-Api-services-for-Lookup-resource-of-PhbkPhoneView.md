#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Web Api Services for Modeling repo ](#Web-Api-Services-for-Modeling-repo)
  - [ Web Api Service for LpdPhoneView ](#Web-Api-Service-for-LpdPhoneView)
  - [ Web Api Service for LprPhone01View ](#Web-Api-Service-for-LprPhone01View)
  - [ Web Api Service for LprPhone02View ](#Web-Api-Service-for-LprPhone02View)
  - [ Web Api Service for LprPhone03View ](#Web-Api-Service-for-LprPhone03View)
  - [ Web Api Service for LprPhone04View ](#Web-Api-Service-for-LprPhone04View)
- [ Web Api Services for production ](#Web-Api-Services-for-production)
  - [ Web Api Service for production LpdPhoneView ](#Web-Api-Service-for-production-LpdPhoneView)
  - [ Web Api Service for production LprPhone01View ](#Web-Api-Service-for-production-LprPhone01View)
  - [ Web Api Service for production LprPhone02View ](#Web-Api-Service-for-production-LprPhone02View)
  - [ Web Api Service for production LprPhone03View ](#Web-Api-Service-for-production-LprPhone03View)
  - [ Web Api Service for production LprPhone04View ](#Web-Api-Service-for-production-LprPhone04View)


## Notes
- We need to generate each Web Api service twice. The first time is for modeling. (The `Wizard's repo` for `PhbkDbContext` will be updated). The second time is for production. (The `Wizard's repo` for `LpPhnPhBkContext` will be updated). We can not copy/paste from one repo to another. Entities declared for `PhbkDbContext`-repo differ from those which are defined for `LpPhnPhBkContext`-repo. Some foreign keys for entities of `LpPhnPhBkContext`-repo were removed. 

## Steps required to accomplish the task
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView).

### Web Api Services for Modeling repo
- `LpPhBkControllers` is a destination project
  - `Controllers` is a destination folder
- `PhBkContext`- is a repo Dbcontext to generate the classes
- `DefaultWebApiService.Core.cs.t4` is a t4 script

#### Web Api Service for LpdPhoneView
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LpdDivision](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lpddivision)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki80s01.png)
</details>

#### Web Api Service for LprPhone01View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lprdivision01view)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki80s02.png)
</details>

#### Web Api Service for LprPhone02View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lprdivision01view)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki80s03.png)
</details>

#### Web Api Service for LprPhone03View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lprdivision01view)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki80s04.png)
</details>

#### Web Api Service for LprPhone04View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-modeling-lprdivision01view)
- the settings are as follows:
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki80s05.png)
</details>


### Web Api Services for production
- `LpPhBkControllers` is a destination project
  - `Controllers` is a destination folder
- `LpPhnPhBkContext`- is a repo Dbcontext to generate the classes
- `DefaultWebApiService.Core.cs.t4` is a t4 script

#### Web Api Service for production LpdPhoneView
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LpdDivision](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#Web-Api-Services-for-LpdDivision)
- the settings are as for [ Web Api Service for LpdPhoneView ](#Web-Api-Service-for-LpdPhoneView)

#### Web Api Service for production LprPhone01View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-lprdivision01view)
- the settings are as for [ Web Api Service for LprPhone01View ](#Web-Api-Service-for-LprPhone01View)

#### Web Api Service for production LprPhone02View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-lprdivision01view)
- the settings are as for [ Web Api Service for LprPhone02View ](#Web-Api-Service-for-LprPhone02View)

#### Web Api Service for production LprPhone03View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-lprdivision01view)
- the settings are as for [ Web Api Service for LprPhone03View ](#Web-Api-Service-for-LprPhone03View)

#### Web Api Service for production LprPhone04View
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 041 for LprDivision01View](https://github.com/chempkovsky/CS82ANGULAR/wiki/041-Web-Api-services-for-Lookup-resource-of-PhbkDivisionView#web-api-services-for-lprdivision01view)
- the settings are as for [ Web Api Service for LprPhone04View ](#Web-Api-Service-for-LprPhone04View)
