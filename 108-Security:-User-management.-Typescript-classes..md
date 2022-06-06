#### [ Two aspects ](#Two-aspects)
#### [ Notes ](#Notes)

## Two aspects
Security has two aspects: Authentication and Authorization

## Notes
- Before this article, we used to generate typescript classes with `PhbkDbContext`-Dbcontext as a Wizard's Repo.
- In the [article 012.1](https://github.com/chempkovsky/CS82ANGULAR/wiki/012.1-Auxiliary-Angular-Typescript-Classes-Material-UI) we generated Auxiliary classes. All information about created object was persisted in a Wizard's Repo of `PhbkDbContext`
- Now, `aspnetchckdbcontext` will be used to generate the Typescript code. But the `aspnetchckdbcontext` Repo does not contain information about the common classes that have already been created in the project.
- Thus, our veri first task is to import common classes info in `aspnetchckdbcontext`-Repo from `PhbkDbContext`-Repo.
  - There is a `import common staff`-button on one of the page of **JavaScript Wizard**. But we do not recommend to use this functionality (it's under the development). 
  - Instead, we will show how to copy/paste json fragment from `PhbkDbContext`-Repo in `aspnetchckdbcontext`-Repo.
  