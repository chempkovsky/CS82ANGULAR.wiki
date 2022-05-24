#### [ Using DBContext Wizard is absolutely necessary ](#Using-DBContext-Wizard-is-absolutely-necessary)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Run DBContext Wizard ](#Run-DBContext-Wizard)
- [ First page of DBContext Wizard ](#First-page-of-DBContext-Wizard)
- [ Second page of DBContext Wizard ](#Second-page-of-DBContext-Wizard)
- [ Sixth page of DBContext Wizard ](#Sixth-page-of-DBContext-Wizard)
- [ Primary Key page of DBContext Wizard ](#Primary-Key-page-of-DBContext-Wizard)
- [ Unique Key page of DBContext Wizard ](#Unique-Key-page-of-DBContext-Wizard)
- [ Second page of DBContext Wizard second time ](#Second-page-of-DBContext-Wizard-second-time)


#### Using DBContext Wizard is absolutely necessary
- read [the following article as reminder](https://github.com/chempkovsky/CS82ANGULAR/wiki/009-Create(modify)-DBContext-for-the-first-entity-(PhoneType)#using-dbcontext-wizard-is-absolutely-necessary)

#### Steps required to accomplish the task
##### Run DBContext Wizard
- repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/009-Create(modify)-DBContext-for-the-first-entity-(PhoneType)#run-dbcontext-wizard)

##### First page of DBContext Wizard
- repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/009-Create(modify)-DBContext-for-the-first-entity-(PhoneType)#First-page-of-DBContext-Wizard)

##### Second page of DBContext Wizard
- repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/009-Create(modify)-DBContext-for-the-first-entity-(PhoneType)#Second-page-of-DBContext-Wizard-again)

##### Sixth page of DBContext Wizard
On the Sixth page of the Wizard choose `PhBkEntity.csproj` and `PhbkEnterprise`-class and click `Add Required property to Db-context`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki21s01.png)
</details>

It will add the following lines of code to the PhbkDbContext.cs file.

````csharp
        public DbSet<PhbkEnterprise> PhbkEnterpriseDbSet {
            get => Set<PhbkEnterprise>();
            
        }
````
In addition the content of the second page of the Wizard has changed. Now it shows the message about the primary Key of the entity. Click `Modify`-button. (It will show Primary Key page of DBContext Wizard.)

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki21s02.png)
</details>

##### Primary Key page of DBContext Wizard
- On the Primary Key page 
  - choose `EntrprsId`-property to be used as a primary key, 
  - choose `HasKey.Net.Core.cs.t4`-script to generate the code
  - click `Create(modify)`-button
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki21s03.png)
</details>

It modifies `OnModelCreating`-method of the DbContext class as shown below:
<details>
  <summary>Click to show the code</summary>

````csharp
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
             ...
             modelBuilder.Entity<PhbkEnterprise>().HasKey(p => p.EntrprsId);
             ...
        }
````
</details>

Click `Next`-button to navigate to Unique Key page of DBContext Wizard

##### Unique Key page of DBContext Wizard
- On the Primary Key page 
  - enter `EntrprsNameUK` as a unique key name. The Unique key **name** is a **required** property. It is used by the generator scripts.
  - choose `EntrprsName`-property to be used as a Unique key, 
  - choose `HasAlternateKey.Net.Core.cs.t4`-script to generate the code
  - click `Create(modify)`-button
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki21s04.png)
</details>


It modifies `OnModelCreating`-method of the DbContext class as shown below:
<details>
  <summary>Click to show the code</summary>

````csharp
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
             ...
             modelBuilder.Entity<PhbkEnterprise>().HasAlternateKey(p => p.EntrprsName).HasName("EntrprsNameUK");
             ...
        }
````
</details>

##### Second page of DBContext Wizard second time
Click `Cancel`-button to close DBContext Wizard

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki21s05.png)
</details>

            
