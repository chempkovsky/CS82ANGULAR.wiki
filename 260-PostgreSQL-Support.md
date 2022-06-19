#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)

## Notes
- We moved all WebApi controllers to separate projects
  - thus, we need to add only two projects with a few lines of code

## Steps required to accomplish the task
### Create Lookup WebApi project
- in the solution folder run the commands:
````
dotnet new webapi -o LpPhBkPostgreSqlWebApp
dotnet sln PhonebookSolution.sln add LpPhBkPostgreSqlWebApp/LpPhBkPostgreSqlWebApp.csproj --solution-folder Server
dotnet add LpPhBkPostgreSqlWebApp/LpPhBkPostgreSqlWebApp.csproj package LinqKit.Microsoft.EntityFrameworkCore
dotnet add LpPhBkPostgreSqlWebApp/LpPhBkPostgreSqlWebApp.csproj package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add LpPhBkPostgreSqlWebApp/LpPhBkPostgreSqlWebApp.csproj package MassTransit.RabbitMQ
dotnet add LpPhBkPostgreSqlWebApp/LpPhBkPostgreSqlWebApp.csproj package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add LpPhBkPostgreSqlWebApp/LpPhBkPostgreSqlWebApp.csproj reference LpPhBkContext/LpPhBkContext.csproj
dotnet add LpPhBkPostgreSqlWebApp/LpPhBkPostgreSqlWebApp.csproj reference LpPhBkViews/LpPhBkViews.csproj
dotnet add LpPhBkPostgreSqlWebApp/LpPhBkPostgreSqlWebApp.csproj reference LpPhBkControllers/LpPhBkControllers.csproj
````


### Create main WebApi project
- in the solution folder run the commands:
````
dotnet new webapi -o PhBkPostgreSqlWebApp
dotnet sln PhonebookSolution.sln add PhBkPostgreSqlWebApp/PhBkPostgreSqlWebApp.csproj --solution-folder Server
dotnet add PhBkPostgreSqlWebApp/PhBkPostgreSqlWebApp.csproj package LinqKit.Microsoft.EntityFrameworkCore
dotnet add PhBkPostgreSqlWebApp/PhBkPostgreSqlWebApp.csproj package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add PhBkPostgreSqlWebApp/PhBkPostgreSqlWebApp.csproj package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add PhBkPostgreSqlWebApp/PhBkPostgreSqlWebApp.csproj package MassTransit.RabbitMQ
dotnet add PhBkPostgreSqlWebApp/PhBkPostgreSqlWebApp.csproj package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add PhBkPostgreSqlWebApp/PhBkPostgreSqlWebApp.csproj reference PhBkContext/PhBkContext.csproj
dotnet add PhBkPostgreSqlWebApp/PhBkPostgreSqlWebApp.csproj reference PhBkViews/PhBkViews.csproj
dotnet add PhBkPostgreSqlWebApp/PhBkPostgreSqlWebApp.csproj reference PhBkControllers/PhBkControllers.csproj
````

### Modify appsettings json
- We need to change only connection strings

- for LpPhBkPostgreSqlWebApp the `appsettings.json` will be as follows
<details>
  <summary>Click to show the file</summary>

````json
````
</details>

- for PhBkPostgreSqlWebApp the `appsettings.json` will be as follows
<details>
  <summary>Click to show the file</summary>

````json
````
</details>


### Modify Program file
- We only need to change the code related to Dbcontexts

- for LpPhBkPostgreSqlWebApp the `Program.cs` will be as follows
<details>
  <summary>Click to show the file</summary>

````csharp
````
</details>

- for PhBkPostgreSqlWebApp the `Program.cs` will be as follows
<details>
  <summary>Click to show the file</summary>

````csharp
````
</details>