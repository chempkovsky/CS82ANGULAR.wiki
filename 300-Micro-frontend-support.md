### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Reading ](#Reading)
- [ What we are going to create ](#What-we-are-going-to-create)
- [ Create Angular Repository ](#Create-Angular-Repository)
- [ AngularPhonebook app ](#AngularPhonebook-app)
  - [ Create AngularPhonebook app ](#Create-AngularPhonebook-app)
  - [ Create common-modules library ](#Create-common-modules-library)
  - [ Create common-interfaces library ](#Create-common-interfaces-library)
  - [ Create common-services library ](#Create-common-services-library)
  - [ Create common-formatters library ](#Create-common-formatters-library)
  - [ Create common-components library ](#Create-common-components-library)
  - [ Create common-auth library ](#Create-common-auth-library)
  - [ Generate AssetsFolderData script ](#Generate-AssetsFolderData-script)
  - [ Generate appCompAndModule script ](#Generate-appCompAndModule-script)
  - [ Localize note ](#localize-note)
  - [ run app ](#run-app)
  - [ Create phonebook-interfaces library ](#Create-phonebook-interfaces-library)
  - [ Create phonebook-services library ](#Create-phonebook-services-library)

## Steps required to accomplish the task
### Reading
- Micro-frontend app design using [Module Federation](https://www.angulararchitects.io/aktuelles/the-microfrontend-revolution-module-federation-in-webpack-5/)
- [280 Angular 14 Library, Webpack 5, Internationalization](https://github.com/chempkovsky/CS82ANGULAR/wiki/280-Angular-14-Library,-Webpack-5,-Internationalization)
- [281 Angular 14 Library, Lazy loading, Internationalization](https://github.com/chempkovsky/CS82ANGULAR/wiki/281-Angular-14-Library,-Lazy-loading,-Internationalization)
- [Naming the folders for Micro frontend App](https://github.com/chempkovsky/CS82ANGULAR/wiki/016-Naming-the-folders#naming-the-folders-for-micro-frontend-app)

### What we are going to create
- We continue to work with the server side created for monolithic app. Suppose our Visual Studio 22 solution is in the folder:
````
E:\Development\PhonebookSolution\
````
- according to the [rules](https://github.com/chempkovsky/CS82ANGULAR/wiki/016-Naming-the-folders#naming-the-folders-for-micro-frontend-app) we are going to create two apps
  - **AngularPhonebook** for DbContext=[PhbkDbContext](https://github.com/chempkovsky/CS82ANGULAR/wiki/009-Create(modify)-DBContext-for-the-first-entity-(PhoneType)#second-page-of-dbcontext-wizard). It will play the of **Module Federation Shell**.
    - We will place all the generated code for this application in a set of separate libraries.
    - The only app project files that will change:
      - `src/app/app-routing.module.ts` 
      - `src/app/app.component.ts`   
      - `src/app/app.component.txt`   
  - **AngularAsp** for DbContext=[aspnetchckdbcontext](https://github.com/chempkovsky/CS82ANGULAR/wiki/104-Security:-Server-Side-Authorization.-Entities-and-DbContext.#batch-actions-dialog-for-dbcontext). It will play the of **Module Federation Remote**.
    - According to the [note](https://github.com/chempkovsky/CS82ANGULAR/wiki/016-Naming-the-folders#break-the-rules-for-the-second-micro-frontend-app) not all generated code for this application we will place in a set of separate libraries.

### Create Angular Repository
- run windows terminal, **cd** the drive and folder you like
  - our choice was `E:\Development\PhonebookSolution\`
- run the command
````
ng new AngularMatPhonebookSolution --no-create-application
cd AngularMatPhonebookSolution
````
- It will create mono-repo project with one special subfolder = **projects**
  - import **projects**-subfolder into the solution. [Read instruction here](https://github.com/chempkovsky/CS82ANGULAR/wiki/004-CREATING-PROJECTS-TO-START-DEVELOPMENT-for-(Material-UI)#add-angular-micro-frontend-app-project-to-the-solution)

### AngularPhonebook app
#### Create AngularPhonebook app
- the `ng generate application AngularPhonebook`-command is not enough
- please read the [Paragraph with instructions](https://github.com/chempkovsky/CS82ANGULAR/wiki/004-CREATING-PROJECTS-TO-START-DEVELOPMENT-for-(Material-UI)#creating-angular-project-for-micro-frontend-app)

#### Create common modules library
- run windows terminal, **cd** the folder of the mono-repo project. 
  - In our case, we have `E:\Development\PhonebookSolution\AngularMatPhonebookSolution`
- run the command
````
ng generate library common-modules
````
- After creating we 
  - remove all files in the 'projects/common-modules/src/lib'-subfolders
  - modify 'projects/common-modules/src/public-api.ts'-file as follows:
````
/*
 * 
 */
import '@angular/localize/init';
````

- repeat the steps like those of the paragraph [00000 ContextLevelBatch](https://github.com/chempkovsky/CS82ANGULAR/wiki/012.1-Auxiliary-Angular-Typescript-Classes-Material-UI#00000-contextlevelbatch)
  - From inside Visual Studio 2022 
    - right click the 'projects/common-modules/src/lib'-folder
    - run JavaScripts Wizard
    - select `PhbkDbContext`-dbcontext
    - run **context level** batch with a name:
      - `00001-ContextLevelMonoCommonModulesBatch.json` (or `00001-ContextLevelMonoCommonModulesBatch.kendo.json`)
    - **Note:** The script generates the code and modifies 'projects/common-modules/src/public-api.ts'-file

#### Create common interfaces library
- to create the lib run the command
````
ng generate library common-interfaces
````
- Repeat the steps described for `common-modules`-library, but run the script
  - `00002-ContextLevelMonoCommonInterfacesBatch.json`(or `00002-ContextLevelMonoCommonInterfacesBatch.kendo.json`)

#### Create common services library
- to create the lib run the command
````
ng generate library common-services
````
- Repeat the steps described for `common-modules`-library, but run the script
  - `00003-ContextLevelMonoCommonServicesBatch.json`(or `00003-ContextLevelMonoCommonServicesBatch.kendo.json`)

#### Create common formatters library
- to create the lib run the command
````
ng generate library common-formatters
````
- Repeat the steps described for `common-modules`-library, but run the script
  - `00004-ContextLevelMonoCommonFormattersBatch.json`(or `00004-ContextLevelMonoCommonFormattersBatch.kendo.json`)

#### Create common components library
- to create the lib run the command
````
ng generate library common-components
````
- Repeat the steps described for `common-modules`-library, but run the script
  - `00005-ContextLevelMonoCommonComponentsBatch.json`(or `00005-ContextLevelMonoCommonComponentsBatch.kendo.json`)

#### Create common auth library
- to create the lib run the command
````
ng generate library common-auth
````
- Repeat the steps described for `common-modules`-library, but run the script
  - `00201-ContextLevelMonoCommonAuth.json`(or `00201-ContextLevelMonoCommonAuth.kendo.json`)


#### Generate AssetsFolderData script
- Repeat the steps of the [paragraph](https://github.com/chempkovsky/CS82ANGULAR/wiki/012.1-Auxiliary-Angular-Typescript-Classes-Material-UI#00010-AssetsFolderData)
  - From inside Visual Studio 2022 
    - right click the 'projects/AngularPhonebook/src/app'-folder
    - ...
    - select PhbkDbContext-dbcontext
    - generate the script
      - `00010-AssetsFolderData.json`

#### Generate appCompAndModule script
- Repeat the steps of the [paragraph](https://github.com/chempkovsky/CS82ANGULAR/wiki/012.1-Auxiliary-Angular-Typescript-Classes-Material-UI#00010-AssetsFolderData)
  - From inside Visual Studio 2022 
    - right click the 'projects/AngularPhonebook/src/app'-folder
    - ...
    - select PhbkDbContext-dbcontext
    - generate the script
      - `00231-ContextLevelMonoAppCompAndModule.json` (or `00231-ContextLevelMonoAppCompAndModule.kendo.json`)

#### Localize note
- Open `projects/AngularPhonebook/src/polyfills.ts`-file
- Make sure `import 'zone.js';` is before the `import '@angular/localize/init'`, i.e. the correct code is as follows:
````
import 'zone.js';  // Included with Angular CLI.
import '@angular/localize/init';
```` 
#### run app
- run the command
````
ng serve --project=AngularPhonebook -o
````
- make sure, navigation works to *login*, *logout*, ..., *home*.

#### Create phonebook interfaces library
- run the command
````
ng generate library phonebook-interfaces
````
- After creating we 
  - remove all files in the 'projects/phonebook-interfaces/src/lib'-subfolders
  - modify 'projects/phonebook-interfaces/src/public-api.ts'-file as follows:
````
/*
 * 
 */
import '@angular/localize/init';
````
- create `projects/phonebook-interfaces/src/lib/lpd-division`-subfolder
  - right click `projects/phonebook-interfaces/src/lib/lpd-division`-subfolder
  - run JavaScripts Wizard
    - select PhbkDbContext
    - for select `lpd-division-view`
    - run `01101-MonoInterfaces.json`-batch
- repeat with
  - `lpd-emp-first-name`, `lpd-emp-first-name-view` and `01101-MonoInterfaces.json`
  - `lpd-emp-last-name`, `lpd-emp-last-name-view` and `01101-MonoInterfaces.json`
  - `lpd-emp-second-name`, `lpd-emp-second-name-view` and `01101-MonoInterfaces.json`
  - `lpd-phone`, `lpd-phone-view` and `01101-MonoInterfaces.json`
  - `lpr-division01`, `lpr-division01-view` and `01101-MonoInterfaces.json`
  - `lpr-division02`, `lpr-division02-view` and `01101-MonoInterfaces.json`
  - `lpr-employee01`, `lpr-employee01-view` and `01101-MonoInterfaces.json`
  - `lpr-employee02`, `lpr-employee02-view` and `01101-MonoInterfaces.json`
  - `lpr-phone01`, `lpr-phone01-view` and `01101-MonoInterfaces.json`
  - `lpr-phone02`, `lpr-phone02-view` and `01101-MonoInterfaces.json`
  - `lpr-phone03`, `lpr-phone03-view` and `01101-MonoInterfaces.json`
  - `lpr-phone04`, `lpr-phone04-view` and `01101-MonoInterfaces.json`
  - `phbk-division`, `phbk-division-view` and `01101-MonoInterfaces.json`
  - `phbk-employee`, `phbk-employee-view` and `01101-MonoInterfaces.json`
  - `phbk-enterprise`, `phbk-enterprise-view` and `01101-MonoInterfaces.json`
  - `phbk-phone`, `phbk-phone-view` and `01101-MonoInterfaces.json`
  - `phbk-phone-type`, `phbk-phone-type-view` and `01101-MonoInterfaces.json`

- run the command
````
ng build --project=phonebook-interfaces
````

#### Create phonebook services library
- run the command
````
ng generate library phonebook-services
````
- Repeat the steps described for `common-interfaces`-library, but run the script
  - `01401-MonoWebApiService.json`
