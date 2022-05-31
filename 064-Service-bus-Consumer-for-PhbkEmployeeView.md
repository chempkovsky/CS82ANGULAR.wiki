#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Open generated file ](#Open-generated-file)
  - [ Find and replace ](#Find-and-replace)
- [ Configuring MassTransit for an Application ](#Configuring-MassTransit-for-an-Application)


## Notes
- We have already created the [service](https://github.com/chempkovsky/CS82ANGULAR/wiki/060-New-Version-of-Web-Api-service-for-PhbkEmployeeView), which sends data to the bus.
- We have already created the [Helper class](https://github.com/chempkovsky/CS82ANGULAR/wiki/063-Lookup-resource-Helper-Class-for-PhbkEmployeeView) which updates the data to the 
- [MassTransit](https://masstransit-project.com/) introduces [Consumer](https://masstransit-project.com/usage/consumers.html)
- Now we need the code, which receives data from the Service bus and calls the methods of the [Helper class](https://github.com/chempkovsky/CS82ANGULAR/wiki/060-New-Version-of-Web-Api-service-for-PhbkEmployeeView). 
  - with `01025-.masstransit.consumer.cs`-Wizard's script we will generate the code for the Service bus Consumer.
- Since we have two database contexts, `PhbkDbContext` and `LpEmpPhBkContext`, the question is which one to use to run the wizard script.
  - `PhbkDbContext` must be used to generate **Lookup resource** Service bus Consumer.

## Steps required to accomplish the task
- We do not describe step by step instructions
  - please repeat the steps similar to those described in the [article 043](https://github.com/chempkovsky/CS82ANGULAR/wiki/043-Service-bus-Consumer-for-PhbkDivisionView)
- `LpPhBkControllers` is the destination project
  - `Consumers` is the destination folder
- `PhbkEmployeeView` is a View to generate the class
- `01025-.masstransit.consumer.cs`- is a script type
  - `masstransit.consumer.cs.t4` is a t4 script
- `phbk-employee-view.masstransit.consumer.cs`- file will be created

#### Open generated file
- open `phbk-employee-view.masstransit.consumer.cs`-file
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki64s01.png)
</details>

- We need to make modifications of the `phbk-employee-view.masstransit.consumer.cs`-file

##### Find and replace
  - replace the `using PhBkContext.PhBk;`-line with the `using LpPhBkContext.PhBk;`
  - replace the `PhbkDbContext db`-code with the code `LpEmpPhBkContext db` in the `phbk-employee-view.masstransit.consumer.cs`-file
  - replace the `PhbkDbContext dbcontext`-code with the code `LpEmpPhBkContext dbcontext` in the `phbk-employee-view.masstransit.consumer.cs`-file


- **Note:** The **Lookup resource** Helper and Consumer Classes are the only two classes that need to be modified after generation. We can not use `LpPhbkDbContext` to generate `phbk-employee-view.masstransit.consumer.cs`-file. Without additional foreign keys, the Wizard will not be able to recognize the  group of tables as a **lookup resource**. To be recognizable as a **lookup resource**, `LprEmployee01` and `LprEmployee02` tables must have a foreign key, which references `PhbkEmployeeView`-table. In addition `LprEmployee02` must have a foreign key, which references `PhbkDivision`-table... In short, **find and replace**-approach is optimal.

### Configuring MassTransit for an Application
- open `phbk-employee-view.masstransit.consumer.cs`-file
  - at the beginning of the file you will find instruction of how to setup the app to connect to Service bus
- read the article [Configuring MassTransit for an Application](https://github.com/chempkovsky/CS82ANGULAR/wiki/043-Service-bus-Consumer-for-PhbkDivisionView#Configuring-MassTransit-for-an-Application) to view the setup instruction code.