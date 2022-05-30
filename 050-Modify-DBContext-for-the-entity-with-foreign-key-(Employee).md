#### [ Using DBContext Wizard is absolutely necessary ](#Using-DBContext-Wizard-is-absolutely-necessary)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)

## Using DBContext Wizard is absolutely necessary
- read [the following article as reminder](https://github.com/chempkovsky/CS82ANGULAR/wiki/009-Create(modify)-DBContext-for-the-first-entity-(PhoneType)#using-dbcontext-wizard-is-absolutely-necessary)

## Steps required to accomplish the task
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 028](https://github.com/chempkovsky/CS82ANGULAR/wiki/028-Modify-DBContext-for-the-entity-with-foreign-key-(Division)).
- Before you begin, please modify `Directory.Build.props`-file as it described in the [Reset Directory Build props file](https://github.com/chempkovsky/CS82ANGULAR/wiki/035-Modify-DBContext-for-the-Modeling-Lookup-Resource-of-PhbkDivision#Reset-Directory-Build-props-file)
 
- Primary key will be as follows
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki50s01.png)
</details>

- Foreign key will be as follows
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki50s02.png)
</details>

- Here is a fragment of the `OnModelCreating`-method
````csharp
...
            modelBuilder.Entity<PhbkEmployee>().HasKey(p => p.EmployeeId);
            modelBuilder.Entity<PhbkEmployee>().HasOne(d => d.Division)
                .WithMany(m => m.Employees)
                .HasForeignKey(d => d.DivisionIdRef)
                .HasPrincipalKey(p => p.DivisionId)
                .IsRequired(true)
                .OnDelete(DeleteBehavior.NoAction);
...
````
- after you finish, please modify `Directory.Build.props`-file as it described in the [Reset Directory Build props file again](https://github.com/chempkovsky/CS82ANGULAR/wiki/035-Modify-DBContext-for-the-Modeling-Lookup-Resource-of-PhbkDivision#Reset-Directory-Build-props-file-again)