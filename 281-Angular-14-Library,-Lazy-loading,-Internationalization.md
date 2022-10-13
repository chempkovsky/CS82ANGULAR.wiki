### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Create Angular Repository ](#Create-Angular-Repository)
- [ Create subprojects ](#Create-subprojects)
- [ Generate routing module and component for lib ](#Generate-routing-module-and-component-for-lib)
- [ Modify generated routing module ](#Modify-generated-routing-module)
- [ Add component to the app ](#Add-component-to-the-app)
- [ Modify AppComponent html ](#Modify-AppComponent-html)
- [ Modify public api file ](#Modify-public-api-file)
- [ Build the Lib ](#Build-the-Lib)
- [ Modify routing module of the app ](#Modify-routing-module-of-the-app)
- [ Test app ](#Test-app)

## Steps required to accomplish the task
### Create Angular Repository
- run windows terminal, **cd** the drive and folder you like
  - our choice was `E:\`
- run the command
````
ng new test-lib --no-create-application
cd test-lib
````
### Create subprojects
- we continue with the current folder
  - in our case it is `e:\test-lib`
- run the following commands
````
ng generate library lazy-lib
ng generate application lazy-shell
````

### Generate routing module and component for lib
- we continue with the current folder
  - in our case it is `e:\test-lib`
- run the following commands
````
ng generate module lazymodule --routing --project lazy-lib
ng generate component lazymodule/lazycomp  --project lazy-lib
````

### Modify generated routing module
- modify `projects/lazy-lib/src/lib/lazymodule/lazymodule-routing.module.ts` file as follows
````
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { LazycompComponent } from './lazycomp/lazycomp.component';

const routes: Routes = [
  {
    path: '',
    component: LazycompComponent,
    pathMatch: 'full'
  },
];

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule]
})
export class LazymoduleRoutingModule { }
````

### Add component to the app
- we continue with the current folder
  - in our case it is `e:\test-lib`
- run the following command
````
ng generate component shellcomp  --project lazy-shell
````

### Modify AppComponent html
Modify `projects/lazy-shell/src/app/app.component.html` file as follows
 
````
<p>Shell AppComponent works!</p>

<a routerLink="/">Go to ShellComponent</a><br>

<a routerLink="/lazycomponent">Go to  Lazy comp</a>

<router-outlet></router-outlet>
````

### Modify public api file
Modify `projects/lazy-lib/src/public-api.ts` file as follows
````
/*
 * Public API Surface of lazy-lib
 */

// export * from './lib/lazy-lib.service';
// export * from './lib/lazy-lib.component';
// export * from './lib/lazy-lib.module';
export * from './lib/lazymodule/lazymodule.module';
````

### Build the Lib
- we continue with the current folder
  - in our case it is `e:\test-lib`
- run the following command

````
ng build --project lazy-lib
````

### Modify routing module of the app
Modify `projects/lazy-shell/src/app/app-routing.module.ts` file as follows
````
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { ShellcompComponent } from './shellcomp/shellcomp.component';

const routes: Routes = [
 { 
    path: '', 
    component: ShellcompComponent, 
    pathMatch: 'full'
 },
 {
  path: 'lazycomponent',
  loadChildren: () => import('lazy-lib').then(m=>m.LazymoduleModule)
 }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
````

### Test app
- we continue with the current folder
  - in our case it is `e:\test-lib`
- run the following command
````
ng serve -o --project lazy-shell
````
- **make sure the navigation is working properly !!!**