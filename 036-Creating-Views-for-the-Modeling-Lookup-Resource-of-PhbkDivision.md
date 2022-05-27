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

- [ Views for LprDivision01 ](#Views-for-LprDivision01)
  - [ Run ModelViews Wizard for LprDivision01 ](#Run-ModelViews-Wizard-for-LprDivision01)
  - [ First page of the Wizard for LprDivision01 ](#First-page-of-the-Wizard-for-LprDivision01)
  - [ Second page of the Wizard for LprDivision01 ](#Second-page-of-the-Wizard-for-LprDivision01)
  - [ Third page of the Wizard for LprDivision01 ](#Third-page-of-the-Wizard-for-LprDivision01)
  - [ Fourth page of the Wizard for LprDivision01 ](#Fourth-page-of-the-Wizard-for-LprDivision01)
  - [ Fifth page of the Wizard for LprDivision01 ](#Fifth-page-of-the-Wizard-for-LprDivision01)
  - [ Sixth page of the Wizard for LprDivision01 ](#Sixth-page-of-the-Wizard-for-LprDivision01)
  - [ Seventh page of the Wizard for LprDivision01 ](#Seventh-page-of-the-Wizard-for-LprDivision01)
  - [ Eighth page of the Wizard for LprDivision01 ](#Eighth-page-of-the-Wizard-for-LprDivision01)
  - [ Ninth page of the Wizard for LprDivision01 ](#Ninth-page-of-the-Wizard-for-LprDivision01)

- [ Views for LprDivision02 ](#Views-for-LprDivision02)
  - [ Run ModelViews Wizard for LprDivision02 ](#Run-ModelViews-Wizard-for-LprDivision02)
  - [ First page of the Wizard for LprDivision02 ](#First-page-of-the-Wizard-for-LprDivision02)
  - [ Second page of the Wizard for LprDivision02 ](#Second-page-of-the-Wizard-for-LprDivision02)
  - [ Third page of the Wizard for LprDivision02 ](#Third-page-of-the-Wizard-for-LprDivision02)
  - [ Fourth page of the Wizard for LprDivision02 ](#Fourth-page-of-the-Wizard-for-LprDivision02)
  - [ Fifth page of the Wizard for LprDivision02 ](#Fifth-page-of-the-Wizard-for-LprDivision02)
  - [ Sixth page of the Wizard for LprDivision02 ](#Sixth-page-of-the-Wizard-for-LprDivision02)
  - [ Seventh page of the Wizard for LprDivision02 ](#Seventh-page-of-the-Wizard-for-LprDivision02)
  - [ Eighth page of the Wizard for LprDivision02 ](#Eighth-page-of-the-Wizard-for-LprDivision02)
  - [ Ninth page of the Wizard for LprDivision02 ](#Ninth-page-of-the-Wizard-for-LprDivision02)
#### [ Reset Directory Build props file again ](#Reset-Directory-Build-props-file-again)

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
- To Add a View to the project
  - Run Visual Studio and Open “PhonebookSolution” solution
  - Right Click “PhBk” of the `LpPhBkViews`-project and select “ModelView Wizard” menu item to open the Wizard dialog
    - **Note:** `LpPhBkViews`-project is used instead of `PhBkViews`-project 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s03.png)
</details>

##### First page of the Wizard for LpdDivision
- On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be created. Click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s04.png)
</details>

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


- The `LpdDivisionView.cs` and `LpdDivisionViewPage.cs` will be created in the `PhBk`-folder of the `LpPhBkViews.csproj`-project. 
- Open each file and put all generated code inside `#if (!NOTMODELING) ... #endif`-operator
<details>
  <summary>Click to show the code</summary>

````csharp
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
````
</details>

- and 
<details>
  <summary>Click to show the code</summary>

````csharp
namespace PhBkViews.PhBk {
    public class LpdDivisionViewPage {
        public int page { get; set; }
        public int pagesize { get; set; }
        public int pagecount { get; set; }
        public int total { get; set; }
        public List<LpdDivisionView> items { get; set; } = null!;
    }
}
````
</details>

#### Views for LprDivision01
##### Run ModelViews Wizard for LprDivision01
- repeat the steps describe in article: [ Run ModelViews Wizard for LpdDivision ](#Run-ModelViews-Wizard-for-LpdDivision) 

##### First page of the Wizard for LprDivision01
- repeat the steps describe in article: [ First page of the Wizard for LpdDivision ](#First-page-of-the-Wizard-for-LpdDivision)

##### Second page of the Wizard for LprDivision01
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Second-page-of-the-Wizard)

##### Third page of the Wizard for LprDivision01
- On the third page of the Wizard we select Entity for the View. Choose `PhBkEntity.csproj` and `LprDivision01`-class and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s05.png)
</details>

##### Fourth page of the Wizard for LprDivision01
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#fourth-page-of-the-wizard)

##### Fifth page of the Wizard for LprDivision01
- On the fifth page of the Wizard we define subset of properties, we turn on `Jenerate JsonProperty Attribute`-CheckBox, we `Title` and `Plural Title` for the given view. 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s06.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / Division: DivisionRefs01` node in the tree
  - In the right panel select master View (in our case it is `PhbkDivisionView`)

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s07.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / Division: DivisionRefs01` node in the tree
  -  In the right panel replace `DivisionPhbkDivisionView` with `D` in the `Foreign Key Prefix`-control

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s08.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / Division: DivisionRefs01` node in the tree
  -  expand `Properties`-sub node
    - uncheck **All** properties

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s09.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / DivisionNameDict: DivisionRefs01` node in the tree
  - In the right panel select master View (in our case it is `LpdDivisionView`)

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s10.png)
</details>


- On the fifth page of the Wizard click `Foreign Keys / DivisionNameDict: DivisionRefs01` node in the tree
  -  In the right panel replace `DivisionNameDictLpdDivisionView` with `ND` in the `Foreign Key Prefix`-control

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s11.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / DivisionNameDict: DivisionRefs01` node in the tree
  -  expand `Properties`-sub node
    - uncheck **All** properties

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s12.png)
</details>

- click `Next`-button

#### Sixth page of the Wizard for LprDivision01
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Sixth-page-of-the-Wizard)

#### Seventh page of the Wizard for LprDivision01
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#seventh-page-of-the-wizard)

#### Eighth page of the Wizard for LprDivision01
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#eighth-page-of-the-wizard)

#### Ninth page of the Wizard for LprDivision01
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#ninth-page-of-the-wizard)


The `LprDivision01View.cs` and `LprDivision01ViewPage.cs` will be created in the `PhBk`-folder of the `LpPhBkViews.csproj`-project

<details>
  <summary>Click to show the code</summary>

````csharp
using System.ComponentModel.DataAnnotations;
using System.Text.Json.Serialization;


namespace LpPhBkViews.PhBk {
    public class LprDivision01View {
        // [JsonProperty(PropertyName = "divisionId")]
        [JsonPropertyName("divisionId")]
        [Required]
        [Display(Description="Row id",Name="Id of the Division",Prompt="Enter Division Id",ShortName="Division Id")]
        public System.Int32  DivisionId { get; set; }

        // [JsonProperty(PropertyName = "divisionNameIdRef")]
        [JsonPropertyName("divisionNameIdRef")]
        [Required]
        [Display(Description="Row id",Name="Id of the Division",Prompt="Enter Division Id",ShortName="Division Id")]
        public System.Int32  DivisionNameIdRef { get; set; }

    }
}
````
</details>

- and 
<details>
  <summary>Click to show the code</summary>

````csharp
namespace LpPhBkViews.PhBk {
    public class LprDivision01ViewPage {
        public int page { get; set; }
        public int pagesize { get; set; }
        public int pagecount { get; set; }
        public int total { get; set; }
        public List<LprDivision01View> items { get; set; } = null!;
    }

}
````
</details>


#### Views for LprDivision02
##### Run ModelViews Wizard for LprDivision02
- repeat the steps describe in article: [ Run ModelViews Wizard for LpdDivision ](#Run-ModelViews-Wizard-for-LpdDivision) 

##### First page of the Wizard for LprDivision02
- repeat the steps describe in article: [ First page of the Wizard for LpdDivision ](#First-page-of-the-Wizard-for-LpdDivision)

##### Second page of the Wizard for LprDivision02
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Second-page-of-the-Wizard)

##### Third page of the Wizard for LprDivision02
- On the third page of the Wizard we select Entity for the View. Choose `PhBkEntity.csproj` and `LprDivision02`-class and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s13.png)
</details>

##### Fourth page of the Wizard for LprDivision02
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#fourth-page-of-the-wizard)

##### Fifth page of the Wizard for LprDivision02
- On the fifth page of the Wizard we define subset of properties, we turn on `Jenerate JsonProperty Attribute`-CheckBox, we `Title` and `Plural Title` for the given view. 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s14.png)
</details>


- On the fifth page of the Wizard click `Foreign Keys / Division: DivisionRefs02` node in the tree
  - In the right panel select master View (in our case it is `PhbkDivisionView`)

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s15.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / Division: DivisionRefs02` node in the tree
  -  In the right panel replace `DivisionPhbkDivisionView` with `D` in the `Foreign Key Prefix`-control

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s16.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / Division: DivisionRefs02` node in the tree
  -  expand `Properties`-sub node
    - uncheck **All** properties

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s17.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / Enterprise: DivisionRefs02` node in the tree
  - In the right panel select master View (in our case it is `PhbkEnterpriseView`)
  - Make the setting as they shown below

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s19.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / DivisionNameDict: DivisionRefs02` node in the tree
  - In the right panel select master View (in our case it is `LpdDivisionView`)
  - Make the setting as they shown below

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s20.png)
</details>

- click `Next`-button

#### Sixth page of the Wizard for LprDivision02
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Sixth-page-of-the-Wizard)

#### Seventh page of the Wizard for LprDivision02
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#seventh-page-of-the-wizard)

#### Eighth page of the Wizard for LprDivision02
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#eighth-page-of-the-wizard)

#### Ninth page of the Wizard for LprDivision02
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#ninth-page-of-the-wizard)

The `LprDivision02View.cs` and `LprDivision02ViewPage.cs` will be created in the `PhBk`-folder of the `LpPhBkViews.csproj`-project

### Reset Directory Build props file again
At the end, open `Directory.Build.props`-file and modify it as follows:
````xml
<Project>
    <PropertyGroup>
        <DefineConstants>NOTMODELING</DefineConstants>
    </PropertyGroup>
</Project>
````
- save the `Directory.Build.props`-file
- rebuild `PhBkContext`-project
