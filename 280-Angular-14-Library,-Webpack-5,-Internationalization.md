#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Create Angular Mono Repository ](#Create-Angular-Mono-Repository)


## Notes
- start with a review article on [@angular-architects/module-federation](https://npmmirror.com/package/@angular-architects/module-federation/v/14.0.3)
  - continue with [article series about Module Federation](https://www.angulararchitects.io/aktuelles/dynamic-module-federation-with-angular/).
- our goal is to make sure that **Internationalization** will work correctly with the **Angular 14 library**, **federation module** on the dev bench.
  - we will create a couple of subprojects with type = **remote** 
  - one subproject with type = **shell**
  - one **library** subproject
  - using generated service in the library we will send data from **shell** app to **remote** app

## Steps required to accomplish the task
