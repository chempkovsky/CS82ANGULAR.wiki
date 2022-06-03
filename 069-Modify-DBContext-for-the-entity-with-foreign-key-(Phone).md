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

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki69s01.png)
</details>

- First Foreign key will be as follows
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki69s02.png)
</details>

- second Foreign key will be as follows
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki69s03.png)
</details>

- Here is a fragment of the `OnModelCreating`-method
````csharp
...
            modelBuilder.Entity<PhbkPhone>().HasKey(p => p.PhoneId);
            modelBuilder.Entity<PhbkPhone>().HasOne(d => d.PhoneType)
                .WithMany(m => m.Phones)
                .HasForeignKey(d => d.PhoneTypeIdRef)
                .HasPrincipalKey(p => p.PhoneTypeId)
                .IsRequired(true)
                .OnDelete(DeleteBehavior.NoAction);
            modelBuilder.Entity<PhbkPhone>().HasOne(d => d.Employee)
                .WithMany(m => m.Phones)
                .HasForeignKey(d => d.EmployeeIdRef)
                .HasPrincipalKey(p => p.EmployeeId)
                .IsRequired(true)
                .OnDelete(DeleteBehavior.NoAction);
...
````
- after you finish, please modify `Directory.Build.props`-file as it described in the [Reset Directory Build props file again](https://github.com/chempkovsky/CS82ANGULAR/wiki/035-Modify-DBContext-for-the-Modeling-Lookup-Resource-of-PhbkDivision#Reset-Directory-Build-props-file-again)