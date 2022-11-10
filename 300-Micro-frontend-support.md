### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Reading ](#Reading)
- [ What we are going to create ](#What-we-are-going-to-create)
- [ Create Angular Repository ](#Create-Angular-Repository)
- [ AngularPhonebook app ](#AngularPhonebook-app)
  - [ Create AngularPhonebook app ](#Create-AngularPhonebook-app)
  - [ Create common-modules library ](#Create-common-modules-library)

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
 * Public API Surface of common-auth
 */
import '@angular/localize/init';
````
- From inside Visual Studio 2022 repeat the steps like those of the paragraph [00000 ContextLevelBatch](https://github.com/chempkovsky/CS82ANGULAR/wiki/012.1-Auxiliary-Angular-Typescript-Classes-Material-UI#00000-contextlevelbatch)
  - right click the 'projects/common-modules/src/lib'-folder
  - run JavaScripts Wizard
  - select `PhbkDbContext`-dbcontext
  - run **context level** batch with a name:
    - `00001-ContextLevelMonoCommonModulesBatch.json` (or `00001-ContextLevelMonoCommonModulesBatch.kendo.json`)
  - **Note:** The script generates the code and modifies 'projects/common-modules/src/public-api.ts'-file
