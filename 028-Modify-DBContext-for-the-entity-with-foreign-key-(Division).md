#### [ Using DBContext Wizard is absolutely necessary ](#Using-DBContext-Wizard-is-absolutely-necessary)
- [ Run DBContext Wizard ](#Run-DBContext-Wizard)
- [ First page of DBContext Wizard ](#First-page-of-DBContext-Wizard)
- [ Second page of DBContext Wizard ](#Second-page-of-DBContext-Wizard)
- [ Sixth page of DBContext Wizard ](#Sixth-page-of-DBContext-Wizard)
- [ Primary Key page of DBContext Wizard ](#Primary-Key-page-of-DBContext-Wizard)
- [ Unique Key page of DBContext Wizard ](#Unique-Key-page-of-DBContext-Wizard)
- [ Second page of DBContext Wizard second time ](#Second-page-of-DBContext-Wizard-second-time)
- [ Foreign Keys page of DBContext Wizard ](#Foreign-Keys-page-of-DBContext-Wizard)
- [ Create or Modify Foreign Keys page of DBContext Wizard ](#Create-or-Modify-Foreign-Keys-page-of-DBContext-Wizard)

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

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki28s01.png)
</details>

It will add the following lines of code to the PhbkDbContext.cs file.

````csharp
        public DbSet<PhbkDivision> PhbkDivisionDbSet {
            get => Set<PhbkDivision>();
            
        }
````

In addition the content of the second page of the Wizard has changed. Now it shows the message about the primary Key of the entity. Click `Modify`-button. (It will show Primary Key page of DBContext Wizard.)

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki28s02.png)
</details>

##### Primary Key page of DBContext Wizard
- On the Primary Key page 
  - choose `DivisionId`-property to be used as a primary key, 
  - choose `HasKey.Net.Core.cs.t4`-script to generate the code
  - click `Create(modify)`-button
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki28s03.png)
</details>

It modifies `OnModelCreating`-method of the DbContext class as shown below:
<details>
  <summary>Click to show the code</summary>

````csharp
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
             ...
             modelBuilder.Entity<PhbkDivision>().HasKey(p => p.DivisionId);
             ...
        }
````
</details>

Click `Next`-button to navigate to Unique Key page of DBContext Wizard

##### Unique Key page of DBContext Wizard
We do not require additional unique keys for the `PhbkDivision`-entity, so click `Next`-button on this page. It will navigate to the second page of the wizard.
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki28s04.png)
</details>

##### Second page of DBContext Wizard second time
- To modify Foreign Key Setting click `Next`-button
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki28s05.png)
</details>

##### Foreign Keys page of DBContext Wizard
- The Wizard shown only one foreign key which is not completely defined
  - click first row in the panel
  - click `Next` button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki28s06.png)
</details>


##### Create or Modify Foreign Keys page of DBContext Wizard
- On this page of the Wizard
  - select `EntrprsIdRef`-property of the `PhbkDivision`-entity
  - select `One-to-Many`-type of the foreign key
  - select `OneToCollection.Net.Core.cs.t4`-script
  - click `Create(Modify)`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki28s07.png)
</details>


It will modify `OnModelCreating`-method
````csharp
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            ...
            modelBuilder.Entity<PhbkDivision>().HasOne(d => d.Enterprise)
                .WithMany(m => m.Divisions)
                .HasForeignKey(d => d.EntrprsIdRef)
                .HasPrincipalKey(p => p.EntrprsId)
                .IsRequired(true)
                .OnDelete(DeleteBehavior.NoAction);
            ...
        }
````
- click `Next`-button
  - you will be back on the third page
    - click `Next`-button
      - it shows `Foreign Keys`-page of the Wizard

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki28s08.png)
</details>

- close the Wizard