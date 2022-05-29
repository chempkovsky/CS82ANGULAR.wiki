#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Set up LpPhBkWebApp ](#Set-up-LpPhBkWebApp)
- [ Set up PhBkWebApp ](#Set-up-PhBkWebApp)


## Notes
- We need to set up the `LpPhBkWebApp`-app for the first run and set up the `PhBkWebApp`-app to be able to connect to the Service Bus.


## Steps required to accomplish the task
- Working with `appsettings.json` for RabbitMq we need to have a way to detect if it's a one node server or it's a multi-node cluster. If it's a cluster we should have a way to get a variable length array of IP addresses.
- Read [Options pattern](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-6.0) first.
- Now it's clear that the simplest implementation is to declare custom `options`-class and to use the code like below in the `Program.cs`-file.
````csharp
   ...
   ConfigurationManager configuration = builder.Configuration;
   ...
   var myCustomOptions = new MyCustomOptions();
   configuration.GetSection("section_name_here").Bind(myCustomOptions);
````
- In the article [01005 extforlkup interface for PhbkDivisionView](https://github.com/chempkovsky/CS82ANGULAR/wiki/037-Classes-used-for-interservice-communication-for-Lookup-Resource-of-PhbkDivision#01005-extforlkup-interface-for-PhbkDivisionView), we described the steps to generate the interfaces.
  - open `PhBk/phbk-division-view.extforlkup.interface.cs`-file of the `LpPhBkViews`-project. In addition to interfaces, the `PhbkDivisionViewExtForLkUpConf` class has been declared along with instructions on how to use it. These instructions include
    - Section name of the `appsettings.json`-file
    - The sample code which must be added to `Program.cs`-file
  - read the [article 034](https://github.com/chempkovsky/CS82ANGULAR/wiki/034-CREATING-LOOKUP-RESOURCE-PROJECTS) The `LpPhBkViews`-project is shared by `LpPhBkWebApp` and `LpPhBkWebApp`. Thus, `PhbkDivisionViewExtForLkUpConf`-class you can use in both apps. `LpPhBkWebApp` sends messages. `LpPhBkWebApp` consumes messages. If both apps use the same RabbitMq-server(or cluster) then both apps must use the same RabbitMq-settings.

<details>
  <summary>Click to show the code</summary>

````csharp
#nullable disable
using System.Text.Json.Serialization;
using System.ComponentModel.DataAnnotations;




namespace LpPhBkViews.PhBk {

    public interface IPhbkDivisionViewExtForLkUp {
        public System.Int32  DivisionId { get; set; }

        public System.String  DivisionName { get; set; }

        public System.Int32  EntrprsIdRef { get; set; }

    }

    public interface IPhbkDivisionViewExtForLkUpMsg {
        // 1 - insert; 2 - update; 3 - delete;
        public int Action { get; set; } 
        public IPhbkDivisionViewExtForLkUp OldVals { get; set; } 
        public IPhbkDivisionViewExtForLkUp NewVals { get; set; } 
    }

/*
  
  In the appsettings.json file, you need to add a section as shown below:
  1. If a RabbitMq cluster is present:

  "PhbkDivisionViewExtForLkUpConf": {
    "HostName ": "192.168.100.3",
    "Username": "Admin",
    "Password": "Admin",
    "VirtualHostName": "phbkhost",
    "ClusterIpAddresses": [
      "192.168.100.4",
      "192.168.100.5",
      "192.168.100.6"
    ]
  }


  2. If a RabbitMq cluster is not present:

  "PhbkDivisionViewExtForLkUpConf": {
    "HostName ": "192.168.100.3",
    "Username": "Admin",
    "Password": "Admin",
    "VirtualHostName": "phbkhost",
    "ClusterIpAddresses": []
  }

  3. Add code to the Program.cs file as shown below:

  var builder = WebApplication.CreateBuilder(args);
  ...
  ConfigurationManager configuration = builder.Configuration;
   ...
  var myOptions = new PhbkDivisionViewExtForLkUpConf();
  configuration.GetSection(PhbkDivisionViewExtForLkUpConf.ConfName).Bind(myOptions);

   ...

*/

    public class PhbkDivisionViewExtForLkUpConf {
        public static string ConfName = "PhbkDivisionViewExtForLkUpConf";
        public string HostName { get; set; } = String.Empty;
        public string Username { get; set; } = String.Empty;
        public string Password { get; set; } = String.Empty;
        public string VirtualHostName { get; set; } = String.Empty;
        public string[] ClusterIpAddresses { get; set; } = null!;
    }
}
````
</details>

- Here is the last thing we have to mention. What to do if an application needs more than one **lookup resource** and under the requirements distinct **lookup resource** must use distinct RabbitMq-servers. What if the application requires more than one **lookup resource** and the requirements claim: different **lookup resources** must use different RabbitMq servers. It means, app requires more than one Service Bus to connect to. To answer this question read the article [MultiBus](https://masstransit-project.com/usage/containers/multibus.html). 

### Set up LpPhBkWebApp

