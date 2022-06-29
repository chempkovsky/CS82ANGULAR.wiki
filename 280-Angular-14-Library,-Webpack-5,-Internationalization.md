#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Create Angular Mono Repository ](#Create-Angular-Mono-Repository)
- [ Create subprojects ](#Create-subprojects)
- [ Create Home component for shell subproject ](#Create-Home-component-for-shell-subproject)
- [ Create two modules for mfe1 subproject ](#Create-two-modules-for-mfe1-subproject)
- [ Add two components to each module created in the mfe1 subproject ](#Add-two-components-to-each-module-created-in-the-mfe1-subproject)

## Notes
- start with a review article on [@angular-architects/module-federation](https://npmmirror.com/package/@angular-architects/module-federation/v/14.0.3)
  - continue with [article series about Module Federation](https://www.angulararchitects.io/aktuelles/dynamic-module-federation-with-angular/).
- our goal is to make sure that **Internationalization** will work correctly with the **Angular 14 library**, **federation module** on the dev bench.
  - we will create a couple of subprojects with type = **remote** 
  - one subproject with type = **shell**
  - one **library** subproject
  - using generated service in the library we will send data from **shell** app to **remote** app

## Steps required to accomplish the task
### Create Angular Mono Repository
- run windows terminal, **cd** the drive and folder you like
  - our choice was `E:\`
- run the command
````
ng new ang-monorepo --no-create-application
cd ang-monorepo
````

### Create subprojects
- we continue with the current folder
  - in our case it is `e:\ang-monorepo`
- run the following commands
````
ng generate library share-lib
ng generate application mfe1
ng generate application mfe2
ng generate application shell
````
- for `mfe1`, `mfe2` and `shell` subprojects
  - Angular routing = Yes
  - stylesheet = css

### Create Home component for shell subproject
- we continue with the current folder
  - in our case it is `e:\ang-monorepo`
- run the following command
````
ng generate component home --project shell
````

### Create two modules for mfe1 subproject
- we continue with the current folder
  - in our case it is `e:\ang-monorepo`
- run the following commands
````
ng generate module components/md11 --routing --project mfe1
ng generate module components/md12 --routing --project mfe1
````

### Add two components to each module created in the mfe1 subproject
- we continue with the current folder
  - in our case it is `e:\ang-monorepo`
- run the following commands
````
ng generate component components/md11/master11 --project mfe1
ng generate component components/md11/detail11 --project mfe1
ng generate component components/md12/master12 --project mfe1
ng generate component components/md12/detail12 --project mfe1
````