#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ LpdPhone ](#LpdPhone)
- [ LprPhone01 ](#LprPhone01)
- [ LprPhone02 ](#LprPhone02)
- [ LprPhone03 ](#LprPhone03)
- [ LprPhone04 ](#LprPhone04)
- [ LpPhnPhBkContext ](#LpPhnPhBkContext)

## Steps required to accomplish the task
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 040](https://github.com/chempkovsky/CS82ANGULAR/wiki/040-Database-access-for-Lookup-resource-of-PhbkDivisionView)
- `LpPhBkEntity` is the destination project for the Entities
  - `PhBk` is the destination folder for the Entities
- `LpPhBkContext` is the destination project for the Dbcontext
  - `PhBk` is the destination folder for the Dbcontext
    - `LpPhnPhBkContext` will be **new** Dbcontext for the `PhbkPhoneView` Lookup resource

### LpdPhone
- it repeats the code of the [article 074 for LpdPhone](https://github.com/chempkovsky/CS82ANGULAR/wiki/074-Modeling-Composite-Lookup-Resource-Entities-for-PhbkPhone) except for the namespace.

### LprPhone01
- it repeats the code of the [article 074 for LprPhone01](https://github.com/chempkovsky/CS82ANGULAR/wiki/074-Modeling-Composite-Lookup-Resource-Entities-for-PhbkPhone) except for the namespace.
- In addition one line of code must be removed from the class declaration:
````csharp
        public PhbkPhone Phone { get; set; } = null!;
````

### LprPhone02
- it repeats the code of the [article 074 for LprPhone02](https://github.com/chempkovsky/CS82ANGULAR/wiki/074-Modeling-Composite-Lookup-Resource-Entities-for-PhbkPhone) except for the namespace.
- In addition two lines of code must be removed from the class declaration:
````csharp
        public PhbkPhone Phone { get; set; } = null!;
        public PhbkEmployee Employee { get; set; } = null!;
````

### LprPhone03
- it repeats the code of the [article 074 for LprPhone03](https://github.com/chempkovsky/CS82ANGULAR/wiki/074-Modeling-Composite-Lookup-Resource-Entities-for-PhbkPhone) except for the namespace.
- In addition two lines of code must be removed from the class declaration:
````csharp
        public PhbkPhone Phone { get; set; } = null!;
        public PhbkPhoneType PhoneType { get; set; } = null!;
````

### LprPhone04
- it repeats the code of the [article 074 for LprPhone04](https://github.com/chempkovsky/CS82ANGULAR/wiki/074-Modeling-Composite-Lookup-Resource-Entities-for-PhbkPhone) except for the namespace.
- In addition three lines of code must be removed from the class declaration:
````csharp
        public PhbkPhone Phone { get; set; } = null!;
        public PhbkEmployee Employee { get; set; } = null!;
        public PhbkPhoneType PhoneType { get; set; } = null!;
````

### LpPhnPhBkContext
- it repeats the code of the [article 075](https://github.com/chempkovsky/CS82ANGULAR/wiki/075-Modify-DBContext-for-the-Modeling-Lookup-Resource-of-PhbkPhone) except for the extra foreign keys. The foreign keys which references `PhbkPhone`, `PhbkPhoneType` and `PhbkEmployee` for the `LprPhone01`, `LprPhone02`, `LprPhone03` and `LprPhone04` tables.

<details>
  <summary>Click to show the code</summary>

````csharp
using Microsoft.EntityFrameworkCore;
using LpPhBkEntity.PhBk;

namespace LpPhBkContext.PhBk
{
    public class LpPhnPhBkContext : DbContext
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
            modelBuilder.Entity<LprPhone04>().HasKey(p => new { p.EmployeeIdRef, p.PhoneTypeIdRef, p.LpdPhoneIdRef, p.PhoneId });
            modelBuilder.Entity<LprPhone03>().HasKey(p => new { p.PhoneTypeIdRef, p.LpdPhoneIdRef, p.PhoneId });
            modelBuilder.Entity<LprPhone02>().HasKey(p => new { p.EmployeeIdRef, p.LpdPhoneIdRef, p.PhoneId });
            modelBuilder.Entity<LprPhone01>().HasKey(p => new { p.LpdPhoneIdRef, p.PhoneId });
            modelBuilder.Entity<LpdPhone>().HasAlternateKey(p => p.Phone).HasName("LpdPhoneUK");
            modelBuilder.Entity<LpdPhone>().HasKey(p => p.LpdPhoneId);

            modelBuilder.Entity<LprPhone01>().HasOne(d => d.PhoneDict)
                .WithMany(m => m.PhoneRef01)
                .HasForeignKey(d => d.LpdPhoneIdRef)
                .HasPrincipalKey(p => p.LpdPhoneId)
                .IsRequired(true)
                .OnDelete(DeleteBehavior.NoAction);
            modelBuilder.Entity<LprPhone02>().HasOne(d => d.PhoneDict)
                .WithMany(m => m.PhoneRef02)
                .HasForeignKey(d => d.LpdPhoneIdRef)
                .HasPrincipalKey(p => p.LpdPhoneId)
                .IsRequired(true)
                .OnDelete(DeleteBehavior.NoAction);
            modelBuilder.Entity<LprPhone03>().HasOne(d => d.PhoneDict)
                .WithMany(m => m.PhoneRef03)
                .HasForeignKey(d => d.LpdPhoneIdRef)
                .HasPrincipalKey(p => p.LpdPhoneId)
                .IsRequired(true)
                .OnDelete(DeleteBehavior.NoAction);
            modelBuilder.Entity<LprPhone04>().HasOne(d => d.PhoneDict)
                .WithMany(m => m.PhoneRef04)
                .HasForeignKey(d => d.LpdPhoneIdRef)
                .HasPrincipalKey(p => p.LpdPhoneId)
                .IsRequired(true)
                .OnDelete(DeleteBehavior.NoAction);
        }
    }
}
````
</details>
