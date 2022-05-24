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
- On the third page of the Wizard we select Entity for the View. Choose `PhBkEntity.csproj` and `PhbkDivision`-class and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki29s01.png)
</details>

#### Fourth page of the Wizard
repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#fourth-page-of-the-wizard)

#### Fifth page of the Wizard
- On the fifth page of the Wizard we define subset of properties, we turn on `Jenerate JsonProperty Attribute`-CheckBox, we `Title` and `Plural Title` for the given view. 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki29s02.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / Enterprise: Divisions` node in the tree
  - In the right panel select master View (in our case it is `PhbkEnterpriseView`)

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki29s03.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / Enterprise: Divisions` node in the tree
  -  In the right panel replace `EnterprisePhbkEnterpriseView` with `E` in the `Foreign Key Prefix`-control

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki29s04.png)
</details>

- On the fifth page of the Wizard click `Foreign Keys / Enterprise: Divisions` node in the tree
  -  expand `Properties`-sub node
    - uncheck `EEntrprsId`- property
    - uncheck `EEntrprsDesc`- property
  
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki29s05.png)
</details>

- click `Next`-button
