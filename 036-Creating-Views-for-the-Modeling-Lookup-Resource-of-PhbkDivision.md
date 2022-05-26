#### [ Definition ](#Definition)
#### [ Reset Directory Build props file ](#Reset-Directory-Build-props-file)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Views for LpdDivision ](#Views-for-LpdDivision)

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
##### Run ModelViews Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Run-ModelViews-Wizard)

##### First page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#First-page-of-the-Wizard)

##### Second page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#Second-page-of-the-Wizard)

##### Third page of the Wizard
- On the third page of the Wizard we select Entity for the View. Choose `PhBkEntity.csproj` and `LpdDivision`-class and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki36s01.png)
</details>
