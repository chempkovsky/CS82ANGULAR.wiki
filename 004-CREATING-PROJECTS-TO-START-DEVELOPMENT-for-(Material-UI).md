#### [ Organizing folders ](#Organizing-folders)
#### [ Solution ](#Solution)
#### The web application that we are going to create will consist of two main parts:
- [ Server side ](#Server-side)
  - [ Entity Framework project ](#Entity-Framework-project)
  - [ DbContext project ](#DbContext-project)
  - [ Views or Dto project ](#Views-or-Dto-project)
  - [ WebApi project ](#WebApi-project)
  - [ Run Visual Studio 2022 ](#Run-Visual-Studio-2022)
    - [ Remove Class1 files ](#Remove-Class1-files)
    - [ Remove WeatherForecastController ](#Remove-WeatherForecastController)
    - [ Remove WeatherForecast ](#Remove-WeatherForecast)
- [ Client side ](#Client-side)


### Organizing folders
This presentation explains how to create projects **for the client and server sides**.
- Let's start by organizing folders:
  - **Suppose**, the root folder name for all projects will be
     `E:\Development\PhonebookSolution`

### Solution
- run **Command Prompt** and make `E:\Development\PhonebookSolution` folder active
````
C:\>e:
e:\>cd E:\Development\PhonebookSolution
E:\Development\PhonebookSolution>
````
- create solution
````
dotnet new sln -n PhonebookSolution
````

### Server side
#### Entity Framework project
````
dotnet new classlib -o PhBkEntity
dotnet sln PhonebookSolution.sln add PhBkEntity/PhBkEntity.csproj --solution-folder Server
dotnet add PhBkEntity/PhBkEntity.csproj package Microsoft.EntityFrameworkCore
````

#### DbContext project
````
dotnet new classlib -o PhBkContext
dotnet sln PhonebookSolution.sln add PhBkContext/PhBkContext.csproj --solution-folder Server
dotnet add PhBkContext/PhBkContext.csproj package Microsoft.EntityFrameworkCore
dotnet add PhBkContext/PhBkContext.csproj reference PhBkEntity/PhBkEntity.csproj
````

#### Views or Dto project
````
dotnet new classlib -o PhBkViews
dotnet sln PhonebookSolution.sln add PhBkViews/PhBkViews.csproj --solution-folder Server
`````

#### WebApi project
````
dotnet new webapi -o PhBkWebApp
dotnet sln PhonebookSolution.sln add PhBkWebApp/PhBkWebApp.csproj --solution-folder Server
dotnet add PhBkWebApp/PhBkWebApp.csproj reference PhBkContext/PhBkContext.csproj
dotnet add PhBkWebApp/PhBkWebApp.csproj reference PhBkViews/PhBkViews.csproj
````
#### Run Visual Studio 2022
##### Remove Class1 files 
- In the following projects remove the file Class1.cs:
  - PhBkContext
  - PhBkEntity
  - PhBkViews
##### Remove WeatherForecastController
- In the following project remove the file WeatherForecastController.cs:
  - PhBkWebApp
##### Remove WeatherForecast
- In the following project remove the file WeatherForecast.cs:
  - PhBkWebApp

![Solution structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki04s01.png)

### Client side