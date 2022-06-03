#### [ Notes ](#Notes)
#### [ Lookup dictionaries ](#Lookup-dictionaries)
- [ Lookup dictionary for Phone ](#Lookup-dictionary-for-Phone)
#### [ refs tables ](#refs-tables)
- [ lookup refs for along mode ](#lookup-refs-for-along-mode)

## Notes
- We are going to create **Lookup Resource** for `Phone`-scalar property of `PhbkPhoneView`.
- According to the [requirements 033](https://github.com/chempkovsky/CS82ANGULAR/wiki/033-Problem-with-full-table-scan) we need to create three **lookup dictionary**-table and **THREE** **lookup refs**-table. 
  - The number of the **lookup refs**-tables depends on the number of the foreign keys. 
    - For all entities before current we created two **lookup refs**-tables, since each of those entities had only one foreign key.
    - Current `PhbkPhone`-entity has two foreign keys. Thus, we need one **lookup refs**-table for the first foreign key, one **lookup refs**-table for the second foreign key, and one **lookup refs**-table for the pair of the foreign keys (first + second)
- **Reminder:** each dictionary table
  - should have two columns:
    - row id column with a primary key on it
    - data column with a unique key on it
    - the name of the data column must be the same as column name of the `PhbkPhone`-table
- Naming prefix for the **lookup dictionary**-tables will be `Lpd` (which means lookup dictionary)
- Naming prefix for the **lookup refs**-tables will be `Lpr` (which means lookup refs)

## Lookup dictionaries
### Lookup dictionary for Phone
- `LpdPhone` will be the name of the dictionary table
- According to the [requirements 033](https://github.com/chempkovsky/CS82ANGULAR/wiki/033-Problem-with-full-table-scan) the class declaration must be inside of `#if (!NOTMODELING) ... #endif`-operator.

<details>
  <summary>Click to show the code</summary>

````csharp
#if (!NOTMODELING)
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace PhBkEntity.PhBk
{
    public class LpdPhone
    {
        [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
        [Display(Description = "Row id", Name = "Id of the Row", Prompt = "Enter Row Id", ShortName = "Row Id")]
        [Required]
        public int LpdPhoneId { get; set; }

        [StringLength(20, MinimumLength = 3, ErrorMessage = "Invalid")]
        [Display(Description = "Name of the Phone Type", Name = "Phone", Prompt = "Enter Phone", ShortName = "Phone")]
        [Required]
        public string Phone { get; set; } = null!;
    }
}
#endif
````
</details>


## refs tables
### lookup refs for along mode
 - `along`-mode is a mode in which the component is not used as detail node in master-detail navigation chain and in which the component is not used as detail panel on the `one-to-many`-page.

- According to the [requirements 033](https://github.com/chempkovsky/CS82ANGULAR/wiki/033-Problem-with-full-table-scan)
  - **lookup refs**-table must have the foreign key which references **lookup dictionaries**
  - **lookup refs**-table must have the foreign key which references `PhbkPhone`. It is a table for which we are going to create lookup resource
- `LprPhone01` will be the name for the table
- According to the [requirements 033](https://github.com/chempkovsky/CS82ANGULAR/wiki/033-Problem-with-full-table-scan) the class declaration must be inside of `#if (!NOTMODELING) ... #endif`-operator.
