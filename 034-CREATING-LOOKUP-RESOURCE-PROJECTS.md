#### [ Notes ](#Notes)
#### [ Creating projects ](#Creating-projects)
- [ Command Prompt ](#Command-Prompt)
- [ Entity Framework project ](#Entity-Framework-project)
- [ DbContext project ](#DbContext-project)
- [ Views or Dto project ](#Views-or-Dto-project)
- [ Controllers project ](#Controllers-project)
- [ WebApi project ](#WebApi-project)
- [ Remove Class1 files ](#Remove-Class1-files)
- [ Remove WeatherForecastController ](#Remove-WeatherForecastController)
- [ Remove WeatherForecast ](#Remove-WeatherForecast)
- [ Add PhBk folder ](#Add-PhBk-folder)
- [ Add Controllers folder ](#Add-Controllers-folder)
- [ Reminder ](#Reminder)

## Notes
- read the [article 033](https://github.com/chempkovsky/CS82ANGULAR/wiki/033-Problem-with-full-table-scan) to clarify for which purposes the **lookup resource** is being created
- read the [article 004](https://github.com/chempkovsky/CS82ANGULAR/wiki/004-CREATING-PROJECTS-TO-START-DEVELOPMENT-for-(Material-UI)#Organizing-folders) about created solution and projects.
- the prefix for the names of the newly created projects will be `LpPhBk` which means `LookUp for the Phonebook`.

## Creating projects
#### Command Prompt
- run **Command Prompt** and make `E:\Development\PhonebookSolution` folder active
````
C:\>e:
e:\>cd E:\Development\PhonebookSolution
E:\Development\PhonebookSolution>
````

#### Entity Framework project
````
dotnet new classlib -o LpPhBkEntity
dotnet sln PhonebookSolution.sln add LpPhBkEntity/LpPhBkEntity.csproj --solution-folder Server
dotnet add LpPhBkEntity/LpPhBkEntity.csproj package Microsoft.EntityFrameworkCore
````

#### DbContext project
````
dotnet new classlib -o LpPhBkContext
dotnet sln PhonebookSolution.sln add LpPhBkContext/LpPhBkContext.csproj --solution-folder Server
dotnet add LpPhBkContext/LpPhBkContext.csproj package Microsoft.EntityFrameworkCore
dotnet add LpPhBkContext/LpPhBkContext.csproj package Microsoft.EntityFrameworkCore.SqlServer
dotnet add LpPhBkContext/LpPhBkContext.csproj reference LpPhBkEntity/LpPhBkEntity.csproj
````

#### Views or Dto project
````
dotnet new classlib -o LpPhBkViews
dotnet sln PhonebookSolution.sln add LpPhBkViews/LpPhBkViews.csproj --solution-folder Server
`````

#### Controllers project
````
dotnet new classlib -o LpPhBkControllers
dotnet sln PhonebookSolution.sln add LpPhBkControllers/LpPhBkControllers.csproj --solution-folder Server
dotnet add LpPhBkControllers/LpPhBkControllers.csproj package Microsoft.EntityFrameworkCore
dotnet add LpPhBkControllers/LpPhBkControllers.csproj package LinqKit.Microsoft.EntityFrameworkCore
dotnet add LpPhBkControllers/LpPhBkControllers.csproj reference LpPhBkEntity/LpPhBkEntity.csproj
dotnet add LpPhBkControllers/LpPhBkControllers.csproj reference LpPhBkContext/LpPhBkContext.csproj
dotnet add LpPhBkControllers/LpPhBkControllers.csproj reference LpPhBkViews/LpPhBkViews.csproj
````

With any text editor open `LpPhBkControllers.csproj` and modify `<ItemGroup>...<\ItemGroup>` as it shown below:
````xml
  <ItemGroup>
    ...
    <FrameworkReference Include="Microsoft.AspNetCore.App" />
    ...
  </ItemGroup>
````

#### WebApi project
````
dotnet new webapi -o LpPhBkWebApp -minimal false
dotnet sln PhonebookSolution.sln add LpPhBkWebApp/LpPhBkWebApp.csproj --solution-folder Server
dotnet add LpPhBkWebApp/LpPhBkWebApp.csproj package LinqKit.Microsoft.EntityFrameworkCore
dotnet add LpPhBkWebApp/LpPhBkWebApp.csproj package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add LpPhBkWebApp/LpPhBkWebApp.csproj reference LpPhBkContext/LpPhBkContext.csproj
dotnet add LpPhBkWebApp/LpPhBkWebApp.csproj reference LpPhBkViews/LpPhBkViews.csproj
dotnet add LpPhBkWebApp/LpPhBkWebApp.csproj reference LpPhBkControllers/LpPhBkControllers.csproj
````

#### Remove Class1 files 
- In the following projects remove the file Class1.cs:
  - LpPhBkEntity
  - LpPhBkContext
  - LpPhBkViews
  - LpPhBkControllers

#### Remove WeatherForecastController
- In the following project remove the file WeatherForecastController.cs:
  - LpPhBkWebApp
#### Remove WeatherForecast
- In the following project remove the file WeatherForecast.cs:
  - LpPhBkWebApp

#### Add PhBk folder
- In the following projects add `PhBk` folder 
  - LpPhBkEntity
  - LpPhBkContext
  - LpPhBkViews

#### Add Controllers folder
- In the following projects add `Controllers` folder 

![Solution structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki34s01.png)

#### Reminder
- We created the `Directory.Build.props`-file with the following content. [Read the artricle 004](https://github.com/chempkovsky/CS82ANGULAR/wiki/004-CREATING-PROJECTS-TO-START-DEVELOPMENT-for-(Material-UI)#Organizing-folders)
````xml
<Project>
    <PropertyGroup>
        <DefineConstants>NOTMODELING</DefineConstants>
    </PropertyGroup>
</Project>
````

- We saved `Directory.Build.props`-file in the `E:\Development\PhonebookSolution`-folder.
