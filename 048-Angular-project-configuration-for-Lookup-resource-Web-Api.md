#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Url of LpPhBkWebApp ](#Url-of-LpPhBkWebApp)
- [ config of the Angular project ](#config-of-the-Angular-project)
  - [ AppConfig interface ](#AppConfig-interface)
  - [ assets AppConfig ](#assets-AppConfig)
  - [ AppConfig service ](#AppConfig-service)
  - [ AppGlblSettings service ](#AppGlblSettings-service)
- [Test](#Test)

## Notes
- read the article [034 CREATING LOOKUP RESOURCE PROJECTS](https://github.com/chempkovsky/CS82ANGULAR/wiki/034-CREATING-LOOKUP-RESOURCE-PROJECTS)
  - `LpPhBkWebApp` added to the solution. It means, we got additional Url. 
    - We need to obtain thit new Url.
    - We need to add new Url to the config of the Angular project.
    - We need a mechanism of getting correct Url for different Views.

## Steps required to accomplish the task
### Url of LpPhBkWebApp
- open `Properties/launchSettings.json`-file of the `LpPhBkWebApp.csproj`
  - the Url is `http://localhost:5055`

### config of the Angular project
#### AppConfig interface
- modify the `src\app\shared\interfaces\app-config.interface.ts`-file. We need to add one more property to the interface definition.
  - Add the line `"divisionLpWebApi": string,`
  - Here is a new version

<details>
  <summary>Click to show the code</summary>

````typescript
export interface IAppConfig {
    "webApiUrl": string,
    "securityUrl": string,
    "permissionWebApi": string,
    "divisionLpWebApi": string,
}
````
</details>

#### assets AppConfig
- modify the `src\assets\app-config.json`-file 
  - Add the line `"divisionLpWebApi": "http://localhost:5055/"`
  - Here is a new version

<details>
  <summary>Click to show the code</summary>

````typescript
{
  "webApiUrl": "http://localhost:5165/",
  "securityUrl": "https://localhost:7229/",
  "permissionWebApi": "https://localhost:7229/",
  "divisionLpWebApi": "http://localhost:5055/"
}
````
</details>

#### AppConfig service

- modify the `src\app\shared\services\app-config.service.ts`-file
  - Add the line `divisionLpWebApi: '',`
  - Here is fragment a new version

<details>
  <summary>Click to show the code</summary>

````typescript
...
@Injectable()
export class AppConfigService {
    public _appConfig: IAppConfig  = {
      webApiUrl: '',
      securityUrl: '',
      permissionWebApi: '',
      divisionLpWebApi: '',
    }; 
    constructor (private injector: Injector) { }
...
````
</details>

#### AppGlblSettings service
- modify the `src\app\shared\services\app-glbl-settings.service.ts`-file
- in the `getWebApiPrefix`-method we need to replace the line
````typescript
              reslt = this._settings.config.webApiUrl; 
````

- with the code

````typescript
              if (vwNm === 'LpdDivisionView' || vwNm === 'LprDivision01View' || vwNm === 'LprDivision02View') {
                reslt = this._settings.config.divisionLpWebApi; 
              } else {
                reslt = this._settings.config.webApiUrl; 
              }
````
- Here is a new version of the `getWebApiPrefix`-method

<details>
  <summary>Click to show the code</summary>

````typescript
    public getWebApiPrefix(vwNm: string): string {
        let reslt: string = '';
        if(!(vwNm === null)) {
                //
                // here: defining url by ViewName
                //
              if (vwNm === 'LpdDivisionView' || vwNm === 'LprDivision01View' || vwNm === 'LprDivision02View') {
                reslt = this._settings.config.divisionLpWebApi; 
              } else {
                reslt = this._settings.config.webApiUrl; 
              }
        }
        return reslt;
    } 
````
</details>

### Test
- To start both Web Api apps right click solution node and select `Properties`-menu item
  - in the `Properties`-dialog click `Common Properties/Startup Project`
    - click `Multiple Startup Projects` and select both `PhBkWebApp` and `LpPhBkWebApp`
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki46s07.png)

</details>

- run Webapi apps
- run angular app

- along mode
  - click `list of Divisions` and make sure that filtering by Lookup resource is available only for **re01** table
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki46s05.png)

</details>

- one-to-many mode
  - click `list of Enterprises`
    - select `Divisions` as detail ()
  - and make sure that filtering by Lookup resource is available only for **re02** table
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki46s06.png)

</details>

- Make sure that for both modes (along and one-to-many) lookup is functional and filtering is functional.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki46s08.png)

</details>

- check if insert, update, delete operations on Division Item modify **Lookup resource**. You must be aware, sometimes updated item goes into another place of the query result. Query of the **Lookup resource** returns items without sorting. 

- **Note:** for both modes all database queries are performed on a unique or primary key!!!
