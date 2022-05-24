#### [ Using DBContext Wizard is absolutely necessary ](#Using-DBContext-Wizard-is-absolutely-necessary)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Run DBContext Wizard ](#Run-DBContext-Wizard)
- [ First page of DBContext Wizard ](#First-page-of-DBContext-Wizard)
- [ Second page of DBContext Wizard ](#Second-page-of-DBContext-Wizard)
- [ Third page of DBContext Wizard ](#Third-page-of-DBContext-Wizard)
- [ Fourth page of DBContext Wizard ](#Fourth-page-of-DBContext-Wizard)
- [ Fifth page of DBContext Wizard ](#Fifth-page-of-DBContext-Wizard)
- [ Second page of DBContext Wizard again ](#Second-page-of-DBContext-Wizard-again)
- [ Sixth page of DBContext Wizard ](#Sixth-page-of-DBContext-Wizard)
- [ Primary Key page of DBContext Wizard ](#Primary-Key-page-of-DBContext-Wizard)
- [ Unique Key page of DBContext Wizard ](#Unique-Key-page-of-DBContext-Wizard)
- [ Second page of DBContext Wizard third time ](#Second-page-of-DBContext-Wizard-third-time)

#### Using DBContext Wizard is absolutely necessary
The DBContext Wizard is a tool that creates or modifies an existing DBContext file. There are a lot of such tools. And the question is, "why was it created."
- The answer is as follows:
  - Other wizards (ModelViews, WebApiServices) parse the DBContext file and Entities files for their own needs. But the task of creating full-feature parser is a time consuming. On the other hand, only a few fluent api constructs are used by ModelViews, WebApiServices wizards. So, instead of creating a fully functional parser, I created a small code generator for a very short list of constructs. According to (https://www.entityframeworktutorial.net/efcore/configure-one-to-many-relationship-using-fluent-api-in-ef-core.aspx) some **fluent api** designs can be done in more than one way. To make sure that the **ModelViews and WebApiServices wizards** parse the fluent api structures correctly, a **DBContext Wizard** was developed. So, using **DBContext Wizard** is absolutely necessary. It generates fluent api constructs in a way that **ModelViews and WebApiServices wizards** parse correctly.

#### Steps required to accomplish the task
##### Run DBContext Wizard
- Right Click `PhBk`-folder of the “PhBkContext”-project and Select “DBContext Wizard” menu item to open the Wizard dialog

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s01.png)
</details>

##### First page of DBContext Wizard
The first page of the wizard displays information about the target project, namespace, and folder. Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s02.png)
</details>

##### Second page of DBContext Wizard
So far we don't have a Dbcontext file yet and we need to create it. On the Second page type `PhbkDbContext` in the DbContext-edit box and click `Create DBContext`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s03.png)
</details>

##### Third page of DBContext Wizard
On the Third page choose `DbContext.NET.Core.cs.t4`-template and click `Next`-button
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s04.png)
</details>

##### Fourth page of DBContext Wizard
The fourth page of the wizard shows the t4 code that will be used to create the DBContext file. Click `Next`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s05.png)
</details>

##### Fifth page of DBContext Wizard
The Fifth page of the wizard shows generated code. Click `Save`-button. 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s06.png)
</details>

The `PhbkDbContext.cs` file will be created in the `PhBk` folder of the `PhBkContext` project

<details>
  <summary>Click to show the file</summary>

````csharp
using Microsoft.EntityFrameworkCore;
using System;
using System.Text;
using System.Collections.Generic;
using System.Configuration;

namespace PhBkContext.PhBk
{
    public class PhbkDbContext : DbContext
    {
        //////////////////////////////////////////////////////////////////
        /// reset ".UseSqlServer"
        /// reset "ConfigurationManager.ConnectionStrings"
        /// optionsBuilder.UseSqlServer(ConfigurationManager.ConnectionStrings["DefaultConnection"].ConnectionString);
        /////////////////////////////////////////////////////////////////
        // protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        // {
        //    optionsBuilder.UseSqlServer(ConfigurationManager.ConnectionStrings["DefaultConnection"].ConnectionString);
        // }


        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
        }
    }
}
````
</details>

Now on the fifth page click `Next`-button. It will return on to second page of the Wizard

##### Second page of DBContext Wizard again
After adding the `PhbkDbContext.cs` file to the project, on the second page of the wizard, select PhBkContext.csproj and the PhBkContext class using the drop-down lists. Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s07.png)
</details>

##### Sixth page of DBContext Wizard
On the Sixth page of the Wizard choose `PhBkEntity.csproj` and `PhbkPhoneType`-class and click `Add Required property to Db-context`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s08.png)
</details>

It will add the following lines of code to the PhbkDbContext.cs file.

````csharp
        public DbSet<PhbkPhoneType> PhbkPhoneTypeDbSet {
            get => Set<PhbkPhoneType>();
            
        }
````
In addition the content of the second page of the Wizard has changed. Now it shows the message about the primary Key of the entity. Click `Modify`-button. (It will show Primary Key page of DBContext Wizard.)

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s09.png)
</details>

##### Primary Key page of DBContext Wizard
- On the Primary Key page 
  - choose `PhoneTypeId`-property to be used as a primary key, 
  - choose `HasKey.Net.Core.cs.t4`-script to generate the code
  - click `Create(modify)`-button
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s10.png)
</details>

It modifies `OnModelCreating`-method of the DbContext class as shown below:
<details>
  <summary>Click to show the code</summary>

````csharp
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<PhbkPhoneType>().HasKey(p => p.PhoneTypeId);

        }
````
</details>

Click `Next`-button to navigate to Unique Key page of DBContext Wizard

##### Unique Key page of DBContext Wizard
We do not require additional unique keys for the `PhbkPhoneType`-entity, so click `Next`-button on this page. It will navigate to the second page of the wizard.
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s11.png)
</details>


##### Second page of DBContext Wizard third time
Click `Cancel`-button to close DBContext Wizard

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki09s12.png)
</details>
