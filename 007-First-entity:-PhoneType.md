According to the rules defined in the article [006 Development Process Cycle](https://github.com/chempkovsky/CS82ANGULAR/wiki/006-The-development-process-cycle)

We can start with any entity from the list: **PhoneType or Enterprise**

Let's start with `PhoneType`

- Step #1:
  - Run Visual Studio and Open `PhonebookSolution`- solution
    - Right Click `PhBk` of the `PhBkEntity`-project
    - Select `Add/Class`-menu item
    - In the dialog enter the name for the class
    - PhbkPhoneType
    - Click `Add`-button
- Step #2:
  - Open `PhbkPhoneType.cs`-file and modify the body of the class as it is shown on the slide

<details>
  <summary>Click to show the PhbkPhoneType.cs file</summary>

````csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace PhBkEntity.PhBk
{
    public class PhbkPhoneType
    {
        [DatabaseGenerated(DatabaseGeneratedOption.None)]
        [Display(Description = "Row id", Name = "Phone Type Id", Prompt = "Enter Phone Type Id", ShortName = "Phone Type Id")]
        [Required]
        public int PhoneTypeId { get; set; }

        [StringLength(20, MinimumLength = 3, ErrorMessage = "Invalid")]
        [Display(Description = "Name of the Phone Type", Name = "Phone Type Name", Prompt = "Enter Phone Type Name", ShortName = "Phone Type Name")]
        [Required]
        public string PhoneTypeName { get; set; } = null!;

        [Display(Description = "Description of the Phone Type", Name = "Phone Type Description", Prompt = "Enter Phone Type Description", ShortName = "Phone Type Description")]
        [StringLength(250, ErrorMessage = "Invalid")]
        public string? PhoneTypeDesc { get; set; }
    }
}
````
</details>

<details>
  <summary>Click to show the project structure</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki07s01.png)
</details>