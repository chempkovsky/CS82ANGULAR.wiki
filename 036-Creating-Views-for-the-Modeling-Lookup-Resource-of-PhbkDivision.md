#### [ Definition ](#Definition)
#### [ Reset Directory Build props file ](#Reset-Directory-Build-props-file)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Views for LpdDivision ](#Views-for-LpdDivision)
  - [ Run ModelViews Wizard for LpdDivision ](#Run-ModelViews-Wizard-for-LpdDivision)
  - [ First page of the Wizard for LpdDivision ](#First-page-of-the-Wizard-for-LpdDivision)
  - [ Second page of the Wizard for LpdDivision ](#Second-page-of-the-Wizard-for-LpdDivision)
  - [ Third page of the Wizard for LpdDivision ](#Third-page-of-the-Wizard-for-LpdDivision)
  - [ Fourth page of the Wizard for LpdDivision ](#Fourth-page-of-the-Wizard-for-LpdDivision)
  - [ Fifth page of the Wizard for LpdDivision ](#Fifth-page-of-the-Wizard-for-LpdDivision)
  - [ Sixth page of the Wizard for LpdDivision ](#Sixth-page-of-the-Wizard-for-LpdDivision)
  - [ Seventh page of the Wizard for LpdDivision ](#Seventh-page-of-the-Wizard-for-LpdDivision)
  - [ Eighth page of the Wizard for LpdDivision ](#Eighth-page-of-the-Wizard-for-LpdDivision)
  - [ Ninth page of the Wizard for LpdDivision ](#Ninth-page-of-the-Wizard-for-LpdDivision)

#### Definition
read [the following article as reminder](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Definition)

### Reset Directory Build props file
Before we start, open `Directory.Build.props`-file and modify it as follows:
````xml
<Project>
    <PropertyGroup>
        <DefineConstants>MODELING</DefineConstants>
    </PropertyGroup>
</Project>
````
- save the `Directory.Build.props`-file
- rebuild `PhBkContext`-project

### Steps required to accomplish the task
#### Views for LpdDivision
##### Run ModelViews Wizard for LpdDivision
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Run-ModelViews-Wizard)

##### First page of the Wizard for LpdDivision
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#First-page-of-the-Wizard)

##### Second page of the Wizard for LpdDivision
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Second-page-of-the-Wizard)

##### Third page of the Wizard for LpdDivision
- On the third page of the Wizard we select Entity for the View. Choose `PhBkEntity.csproj` and `LpdDivision`-class and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s01.png)
</details>

##### Fourth page of the Wizard for LpdDivision
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#fourth-page-of-the-wizard)

##### Fifth page of the Wizard for LpdDivision
- On the fifth page of the Wizard we define subset of properties, we turn on `Jenerate JsonProperty Attribute`-CheckBox, we `Title` and `Plural Title` for the given view. 
- click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s02.png)
</details>

#### Sixth page of the Wizard for LpdDivision
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Sixth-page-of-the-Wizard)

#### Seventh page of the Wizard for LpdDivision
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#seventh-page-of-the-wizard)

#### Eighth page of the Wizard for LpdDivision
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#eighth-page-of-the-wizard)

#### Ninth page of the Wizard for LpdDivision
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#ninth-page-of-the-wizard)


- The `LpdDivisionView.cs` and `LpdDivisionViewPage.cs` will be created in the `PhBk`-folder of the `PhBkViews.csproj`-project. 
- Open each file and put all generated code inside `#if (!NOTMODELING) ... #endif`-operator
<details>
  <summary>Click to show the code</summary>

````csharp
#if (!NOTMODELING)
using System.ComponentModel.DataAnnotations;
using System.Text.Json.Serialization;

namespace PhBkViews.PhBk {
    public class LpdDivisionView {
        // [JsonProperty(PropertyName = "divisionNameId")]
        [JsonPropertyName("divisionNameId")]
        [Required]
        [Display(Description="Row id",Name="Id of the Row",Prompt="Enter Row Id",ShortName="Row Id")]
        public System.Int32  DivisionNameId { get; set; }

        // [JsonProperty(PropertyName = "divisionName")]
        [JsonPropertyName("divisionName")]
        [Required]
        [Display(Description="Name of the Enterprise Division",Name="Name of the Division",Prompt="Enter Division Name",ShortName="Division Name")]
        [StringLength(20,MinimumLength=3,ErrorMessage="Invalid")]
        public System.String  DivisionName { get; set; } = null!;

    }
}
#endif
````
</details>

- and 
<details>
  <summary>Click to show the code</summary>

````csharp
#if (!NOTMODELING)
namespace PhBkViews.PhBk {
    public class LpdDivisionViewPage {
        public int page { get; set; }
        public int pagesize { get; set; }
        public int pagecount { get; set; }
        public int total { get; set; }
        public List<LpdDivisionView> items { get; set; } = null!;
    }
}
#endif
````
</details>