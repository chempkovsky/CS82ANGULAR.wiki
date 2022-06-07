#### [ Two aspects ](#Two-aspects)
#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Run JavaScript Wizard ](#Run-JavaScript-Wizard)
- [ First page of the Wizard ](#First-page-of-the-Wizard)
- [ Second page of the Wizard ](#Second-page-of-the-Wizard)
- [ Third page of the Wizard ](#Third-page-of-the-Wizard)
- [ Fourth page of the Wizard ](#Fourth-page-of-the-Wizard)
- [ Fifth page of the Wizard ](#Fifth-page-of-the-Wizard)
- [ Sixth page of the Wizard ](#Sixth-page-of-the-Wizard)
#### [ Database Contexts ](#Database-Contexts)

## Two aspects
Security has two aspects: Authentication and Authorization

## Notes
- in the [article 104](https://github.com/chempkovsky/CS82ANGULAR/wiki/104-Security:-Server-Side-Authorization.-Entities-and-DbContext.) we created the `aspnetmodel`-table. This table should be used to persist all Views of the application.
- read [the following article as reminder](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Definition).
- populating the `aspnetmodel` table with data can be time-consuming. On the other hand, it's easy to misspell a title or forget a View.
- `30000-AllModelViews.sql`-script can be used to generate the names along with Sql-code (and C# code) which inserts data in the database table.
  - `JavaScript Wizard` must be used to run the script.
  - The script must be run for each Dbcontext of the application.

#### Steps required to accomplish the task
##### Run JavaScript Wizard
- right click any subfolder of any project of the app.
  - for example, `Controllers`-folder of the `PhBkControllers.csproj`-project
- select `JavaScript Wizard`-menu item

#### First page of the Wizard
- click `Next`-button on the first page

#### Second page of the Wizard
- select the project and Dbcontext for which to run the script
  - for example, `PhBkContext.csproj`-project and `PhbkDbContext`-dbcontext
- click `Next`-button

#### Third page of the Wizard
- select any View of the Dbcontext
  - for example, `PhbkPhoneView`
- click `Next`-button

#### Fourth page of the Wizard
- in `Select Action Type`-combo box, select `30000-AllModelViews.sql`
- click `Next`-button

#### Fifth page of the Wizard
- select `AllModelViews.sql.t4`-template
- inside Edit-window
  - modify the values for
    - `int startFromId=...`
    - `string insertSql=...`
    - `string insertCode=...`
- click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki109s01.png)
</details>



#### Sixth page of the Wizard
- copy fragment of the generated code in the clipboard.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki109s02.png)
</details>

## Database Contexts
- here is a list of Database Contexts of the our app
  - `PhbkDbContext`-context of the `PhBkContext.csproj`-project
  - `aspnetchckdbcontext`-context of the `PhBkContext.csproj`-project
  - `AspNetRegistrationDbContex`-context of the `PhBkContext.csproj`-project. Do **not** generate. It repeats the Views of `aspnetchckdbcontext`.
  - `LpEmpPhBkContext`-context of the `LpPhBkContext.csproj`-project. Do **not** generate. It repeats the Views of `PhbkDbContext`.
  - `LpPhbkDbContext`-context of the `LpPhBkContext.csproj`-project. Do **not** generate. It repeats the Views of `PhbkDbContext`.
  - `LpPhnPhBkContext`-context of the `LpPhBkContext.csproj`-project. Do **not** generate. It repeats the Views of `PhbkDbContext`.
