#### [ Definition ](#Definition)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ First page of the Wizard ](#First-page-of-the-Wizard)
- [ Second page of the Wizard ](#Second-page-of-the-Wizard)
- [ Third page of the Wizard ](#Third-page-of-the-Wizard)
- [ Fourth page of the Wizard ](#Fourth-page-of-the-Wizard)
- [ Fifth page of the Wizard ](#Fifth-page-of-the-Wizard)
- [ Sixth page of the Wizard ](#Sixth-page-of-the-Wizard)
- [ Seventh page of the Wizard ](#Seventh-page-of-the-Wizard)
- [ Eighth page of the Wizard ](#Eighth-page-of-the-Wizard)
- [ Ninth page of the Wizard ](#Ninth-page-of-the-Wizard)
#### [ Repo file ](#Repo-file)


#### Definition
read [the following article as reminder](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Definition)

#### Steps required to accomplish the task
##### Run ModelViews Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Run-ModelViews-Wizard)

#### First page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#First-page-of-the-Wizard)

#### Second page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Second-page-of-the-Wizard)

#### Third page of the Wizard
- On the third page of the Wizard we select Entity for the View. Choose `PhBkEntity.csproj` and `PhbkEnterprise`-class and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki22s01.png)
</details>

#### Fourth page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#fourth-page-of-the-wizard)

#### Fifth page of the Wizard
- On the fifth page of the Wizard we define subset of properties, we turn on `Jenerate JsonProperty Attribute`-CheckBox, we `Title` and `Plural Title` for the given view. Click `Next`-button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki22s02.png)
</details>

#### Sixth page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Sixth-page-of-the-Wizard)

#### Seventh page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#seventh-page-of-the-wizard)

The `PhbkEnterpriseView.cs` will be created in the `PhBk`-folder of the `PhBkViews.csproj`-project

<details>
  <summary>Click to show the code</summary>

````csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Linq;
using System.Linq.Expressions;


namespace PhBkViews.PhBk {
    public class PhbkEnterpriseView {
        // [JsonProperty(PropertyName = "entrprsId")]
        [JsonPropertyName("entrprsId")]
        [Required]
        [Display(Description="Row id",Name="Id of the Enterprise",Prompt="Enter Enterprise  Id",ShortName="Enterprise Id")]
        public System.Int32  EntrprsId { get; set; }

        // [JsonProperty(PropertyName = "entrprsName")]
        [JsonPropertyName("entrprsName")]
        [Required]
        [Display(Description="Name of the Enterprise",Name="Name of the Enterprise",Prompt="Enter Enterprise Name",ShortName="Enterprise Name")]
        [StringLength(20,MinimumLength=3,ErrorMessage="Invalid")]
        public System.String  EntrprsName { get; set; } = null!;

        // [JsonProperty(PropertyName = "entrprsDesc")]
        [JsonPropertyName("entrprsDesc")]
        [Display(Description="Description of the Enterprise",Name="Description of the Enterprise",Prompt="Description Enterprise Name",ShortName="Enterprise Description")]
        [StringLength(250,ErrorMessage="Invalid")]
        public System.String ?  EntrprsDesc { get; set; }

    }
}
````
</details>

#### Eighth page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#eighth-page-of-the-wizard)

#### Ninth page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#ninth-page-of-the-wizard)


The `PhbkEnterpriseViewPage.cs` will be created in the `PhBk`-folder of the `PhBkViews.csproj`-project

<details>
  <summary>Click to show the code</summary>

````csharp
//using System;
//using System.Collections.Generic;
//using System.ComponentModel.DataAnnotations;
//using System.Linq;
//using System.Linq.Expressions;
// using Newtonsoft.Json;
// using Newtonsoft.Json.Serialization;


namespace PhBkViews.PhBk {

    public class PhbkEnterpriseViewPage {
        public int page { get; set; }
        public int pagesize { get; set; }
        public int pagecount { get; set; }
        public int total { get; set; }
        public List<PhbkEnterpriseView> items { get; set; } = null!;
    }

}
````
</details>

#### Repo file
- After `Save`-operation in the solution folder the Wizard's repo file will be created(or updated). 
- A separate repo file is created for each DbContext.
- The repo file is updated **only** when you click the save button.

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki10s11.png)
</details>

