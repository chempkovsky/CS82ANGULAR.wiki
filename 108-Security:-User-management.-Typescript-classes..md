#### [ Two aspects ](#Two-aspects)
#### [ Notes ](#Notes)
#### [ Common classes info ](#Common-classes-info)

## Two aspects
Security has two aspects: Authentication and Authorization

## Notes
- Before this article, we used to generate typescript classes with `PhbkDbContext`-Dbcontext as a Wizard's Repo.
- In the [article 012.1](https://github.com/chempkovsky/CS82ANGULAR/wiki/012.1-Auxiliary-Angular-Typescript-Classes-Material-UI) we generated Auxiliary classes. All information about created object was persisted in a Wizard's Repo of `PhbkDbContext`
- Now, `aspnetchckdbcontext` will be used to generate the Typescript code. But the `aspnetchckdbcontext` Repo does not contain information about the common classes that have already been created in the project.
- Thus, our very first task is to import common classes info from `PhbkDbContext`-Repo in `aspnetchckdbcontext`-Repo.
  - There is a `import common staff`-button on one of the page of **JavaScript Wizard**. But we do not recommend to use this functionality (it's under the development). 
  - Instead, we will show how to copy/paste json fragment from `PhbkDbContext`-Repo in `aspnetchckdbcontext`-Repo.

## Common classes info  
- run Visual studio 2022
- open the `PhBkContext.PhBkContext.csproj.PhBkContext.Auth.aspnetchckdbcontext.json`-file, which is a Repo for `aspnetchckdbcontext`
- open the `PhBkContext.PhBkContext.csproj.PhBkContext.PhBk.PhbkDbContext.json`-file, which is a Repo for `PhbkDbContext`
- **Note:** you will find both files in the Solution folder.
- Format both files
  - right click editor window and select `Format document`-menu item
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki108s01.png)
</details>

- Select `CommonStaffs`-section of `PhBkContext.PhBkContext.csproj.PhBkContext.PhBk.PhbkDbContext.json`-file and copy into the clipboard.
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki108s02.png)
</details>

- Replace `"CommonStaffs": null`-line of `PhBkContext.PhBkContext.csproj.PhBkContext.PhBk.PhbkDbContext.json`-file with the clipboard selection.
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki108s03.png)
</details>

- save `PhBkContext.PhBkContext.csproj.PhBkContext.PhBk.PhbkDbContext.json`-file
- close both files