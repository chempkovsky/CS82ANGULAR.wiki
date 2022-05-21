#### [ Notes ](#Notes)
#### [ WebAPI project configuration ](#WebAPI-project-configuration)
- [ additional packages ](#additional-packages)
  - [ package for mssql server ](#package-for-mssql-server)
  - [ package for mysql server ](#package-for-mysql-server)
  - [ package for PostgreSQL server ](#package-for-PostgreSQL-server)
- [ appsettings json file ](#appsettings-json-file)
  - [ appsettings for MsSql server ](#appsettings-for-MsSql-server)
  - [ appsettings for MySql server ](#appsettings-for-MySql-server)
  - [ appsettings for PostgreSQL server ](#appsettings-for-PostgreSQL-server)
- [ Program csharp file ](#Program-csharp-file)
  - [ ConfigurationManager ](#ConfigurationManager)
  - [ Dbcontext definition ](#Dbcontext-definition)
    - [ for mssql server ](#for-mssql-server)
    - [ for mysql server ](#for-mysql-server)
    - [ for PostgreSQL server ](#for-PostgreSQL-server)
  - [ Adding Cors ](#Adding-Cors)

#### [ Angular project configuration ](#Angular-project-configuration)
- [ AppConfig json ](#AppConfig-json)
- [ Folders to generate the Angular componets  ](#Folders-to-generate-the-Angular-componets)
- [ Security is disabled by default ](#Security-is-disabled-by-default)
- [ Loading AppConfig json file before bootstrap app ](#Loading-AppConfig-json-file-before-bootstrap-app)

## Notes
- In this article, we will consider configuring only one DbContext, which corresponds to `PhBkConnection`-connection string. Other DbContexts we will configure later.
- In the current configuration, security will be disabled. We will enable security later.
- In the current configuration, JwtBearer will be disabled. We will enable JwtBearer later.

## WebAPI project configuration

### additional packages
- to add required packages run `cmd` and execute the commands
````
C:\>e:
e:\>cd E:\Development\PhonebookSolution
E:\Development\PhonebookSolution>
````

#### package for mssql server
using `command prompt` execute the command
````
dotnet add PhBkWebApp/PhBkWebApp.csproj package Microsoft.EntityFrameworkCore.SqlServer
````

#### package for mysql server
using `command prompt` execute the command
````
dotnet add PhBkWebApp/PhBkWebApp.csproj package Pomelo.EntityFrameworkCore.MySql
````

#### package for PostgreSQL server
using `command prompt` execute the command
````
dotnet add PhBkWebApp/PhBkWebApp.csproj package Npgsql.EntityFrameworkCore.PostgreSQL
````

### appsettings json file
- `appsettings.json`-file will be used to setup `Database connection strings` and `JWT`-settings
- we assume that you have already installed MsSql(or/and MySql, or/and PostgreSQL) in your local network or virtual environment.
#### appsettings for MsSql server
- suppose 
  - The name of MsSql server is `SVR2016SQL2017`
  - the password of `sa`-user is `my_Password_here`
- At the beginning of the project we need three databases (latter we will add more databases to implement lookup resources):
  - for the PhoneBook tables (`PhBkConnection`-connection string)
  - for AsbNet standard security (`AspNetConnection`-connection string). It's a role based implementation, where each Web Api method is protected with `Role`-attribute.
  - for security extension used by Angular-part of the App (`AuthConnection`-connection string), where for each pair (View + role) permission bitmask is defined (Add/Update/Delete/Select/Full scan filtering). After login Angular App makes request for a list of pairs (View + permission bitmask). The special Web API service returns such a list depending on which roles have been assigned to the current user and how they were defined (`View` + `Role` + `Permission bitmask`). 
- `JWT`-section is for configuring [`jwtbearer`-authentication](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.jwtbearer?view=aspnetcore-6.0)

<details>
  <summary>Click to show the json file</summary>

````
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "PhBkConnection": "Data Source=SVR2016SQL2017;Initial Catalog=PhBkDbDef;Persist Security Info=True;User ID=sa;Password=my_Password_here",
    "AuthConnection": "Data Source=SVR2016SQL2017;Initial Catalog=PhBkDbAuth;Persist Security Info=True;User ID=sa;Password=my_Password_here",
    "AspNetConnection": "Data Source=SVR2016SQL2017;Initial Catalog=PhBkAspNet;Persist Security Info=True;User ID=sa;Password=my_Password_here"
  },
  "JWT": {
    "ValidAudience": "PhBkAudience",
    "ValidIssuer": "PhBkIssuer",
    "Secret": "JWTAuthenticationHIGHsecuredPasswordVVVp1OH7Xzyr"
  }
}

````
</details>

#### appsettings for MySql server
- suppose 
  - The IP-address of MySql server is `192.168.100.3`
  - The port of MySql server is `3306`
  - the name of the root user is `rt`
  - the password of `rt`-user is `myPss@wrd`
- At the beginning of the project we need three databases (latter we will add more databases to implement lookup resources):
  - for the PhoneBook tables (`PhBkConnection`-connection string)
  - for AsbNet standard security (`AspNetConnection`-connection string). It's a role based implementation, where each Web Api method is protected with `Role`-attribute.
  - for security extension used by Angular-part of the App (`AuthConnection`-connection string), where for each pair (View + role) permission bitmask is defined (Add/Update/Delete/Select/Full scan filtering). After login Angular App makes request for a list of pairs (View + permission bitmask). The special Web API service returns such a list depending on which roles have been assigned to the current user and how they were defined (`View` + `Role` + `Permission bitmask`). 
- `JWT`-section is for configuring [`jwtbearer`-authentication](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.jwtbearer?view=aspnetcore-6.0)

<details>
  <summary>Click to show the json file</summary>

````
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "PhBkConnection": "Server= 192.168.100.3;Port=3306;Database=PhdctDbDef;User Id=rt;Password=myPss@wrd",
    "AuthConnection": "Server= 192.168.100.3;Port=3306;Database=PhdctDbAuth;User Id=rt;Password=myPss@wrd",
    "AspNetConnection": "Server= 192.168.100.3;Port=3306;Database=PhBkAspNet;User Id=rt;Password=myPss@wrd"
  },
  "JWT": {
    "ValidAudience": "PhBkAudience",
    "ValidIssuer": "PhBkIssuer",
    "Secret": "JWTAuthenticationHIGHsecuredPasswordVVVp1OH7Xzyr"
  }
}

````
</details>

- note
  - After installing MySql, by default, `root`-user has permission to connect to the server from the `localhost` only. To overcome this limitation we have created another user with a script shown below:

<details>
  <summary>Click to show the sql script</summary>

````
CREATE USER 'rt'@'%' IDENTIFIED BY '*********';
GRANT ALL PRIVILEGES ON *.* TO 'rt'@'%' WITH GRANT OPTION;
````
</details>

#### appsettings for PostgreSQL server

- suppose 
  - The IP-address of PostgreSQL server is `192.168.100.3`
  - The port of PostgreSQL server is `5432`
  - the name of the root user is `postgres`
  - the password of `postgres`-user is `myPss@wrd`
- At the beginning of the project we need three databases (latter we will add more databases to implement lookup resources):
  - for the PhoneBook tables (`PhBkConnection`-connection string)
  - for AsbNet standard security (`AspNetConnection`-connection string). It's a role based implementation, where each Web Api method is protected with `Role`-attribute.
  - for security extension used by Angular-part of the App (`AuthConnection`-connection string), where for each pair (View + role) permission bitmask is defined (Add/Update/Delete/Select/Full scan filtering). After login Angular App makes request for a list of pairs (View + permission bitmask). The special Web API service returns such a list depending on which roles have been assigned to the current user and how they were defined (`View` + `Role` + `Permission bitmask`). 
- `JWT`-section is for configuring [`jwtbearer`-authentication](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.jwtbearer?view=aspnetcore-6.0)

<details>
  <summary>Click to show the json file</summary>

````
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {

    "PhBkConnection": "Server=192.168.100.3;Port=5432;Database=PhdctDbDef;User Id=postgres;Password=myPss@wrd",
    "AuthConnection": "Server=192.168.100.3;Port=5432;Database=PhdctDbAuth;User Id=postgres;Password=myPss@wrd",
    "AspNetConnection": "Server=192.168.100.3;Port=5432;Database=PhdctDbReg;User Id=postgres;Password=myPss@wrd"
  },
  "JWT": {
    "ValidAudience": "PhBkAudience",
    "ValidIssuer": "PhBkIssuer",
    "Secret": "JWTAuthenticationHIGHsecuredPasswordVVVp1OH7Xzyr"
  }
}

````
</details>

### Program csharp file
#### ConfigurationManager
- in the `Program.cs`-file of the `PhBkWebApp`-project
  - right after the line of code

````csharp
var builder = WebApplication.CreateBuilder(args);
````

we declare `configuration`-variable as follows
````csharp
#region configuration
ConfigurationManager configuration = builder.Configuration;
#endregion
````

#### Dbcontext definition
- At the begging of the `Program.cs`-file of the `PhBkWebApp`-project add the lines of code

````csharp
using Microsoft.EntityFrameworkCore;
using PhBkContext.PhBk;
````

##### for mssql server
After declaration of `configuration`-variable add the lines of code

````csharp
#region dbcontexts
builder.Services.AddDbContext<PhbkDbContext>(options =>
    options.UseSqlServer(configuration.GetConnectionString("PhBkConnection")));
#endregion
````

##### for mysql server
After declaration of `configuration`-variable add the lines of code

````csharp
#region dbcontexts
builder.Services.AddDbContext<PhbkDbContext>(options =>
    options.UseMySql(configuration.GetConnectionString("PhBkConnection")), ServerVersion.AutoDetect(configuration.GetConnectionString("PhBkConnection"))));
#endregion
````

##### for PostgreSQL server
After declaration of `configuration`-variable add the lines of code

````csharp
#region dbcontexts
builder.Services.AddDbContext<PhbkDbContext>(options =>
    options.UseNpgsql(configuration.GetConnectionString("PhBkConnection")));
#endregion
````

#### Adding Cors
- In the `Program.cs`-file of the `PhBkWebApp`-project right BEFORE the line
````csharp
var app = builder.Build();
````
add the lines of code
````csharp
builder.Services.AddCors(options => {
    options.AddDefaultPolicy(
        builder => {
            builder.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader();
        });
});
````

- In the `Program.cs`-file of the `PhBkWebApp`-project right AFTER the line

````csharp
var app = builder.Build();
````
add the lines of code

````csharp
app.UseCors();
````

## Angular project configuration
### AppConfig json
- Open the file `Properties/launchSettings.json` of the `PhBkWebApp`-project to get the port of the WebApi under `"profiles":"PhBkWebApp":"applicationUrl"`-var
copy http (or https) port (BUT NOT BOTH) and use it to define `webApiUrl`-var of the `src/assets/app-config.json`-file of the Angular project.

- for instance, having `Properties/launchSettings.json` of the `PhBkWebApp`-project
````json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:9904",
      "sslPort": 44331
    }
  },
  "profiles": {
    "PhBkWebApp": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "swagger",
      "applicationUrl": "https://localhost:7163;http://localhost:5165",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "launchUrl": "swagger",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
````

- we should modify `src/assets/app-config.json`-file as follows:

````json
{
  "webApiUrl": "http://localhost:5165",
  "securityUrl": "https://localhost:7229/",
  "permissionWebApi": "https://localhost:7229/"
}
````
- so `webApiUrl` of `src/assets/app-config.json` is equal to `"profiles":"PhBkWebApp":"applicationUrl"`

### Folders to generate the Angular componets
- Under the `src/app`-folder of the Angular project we create two subfolders:
- `src/app/componets` to generate the Angular components and interfaces
- `src/app/services`  to generate the Angular services

### Security is disabled by default
- open the file `src/app/shared/services/app-glbl-settings.service.ts`. There two methods `getDashBrdMask` and `getViewModelMask`

````javascript
 getDashBrdMask(dshBrd: string): number {
   return 1; // delete this line when dshBrds is ready
   ...
 }

 getViewModelMask(vwModel: string): number {
   return 31; // delete this line when vwModels is ready
   ...
 }
````

### Loading AppConfig json file before bootstrap app
- to load `src/assets/app-config.json` the following service is used
  - `src/app/shared/services/app-config.service.ts`
- since this service is loaded before the application bootstrapped, it has constructor as follows
````javasript
  constructor (private injector: Injector) { }
````
- we will modify the body of `src/app/shared/services/app-config.service.ts`-service and `src/assets/app-config.json`-data file later as the number of application's Urls becomes more than 3. 