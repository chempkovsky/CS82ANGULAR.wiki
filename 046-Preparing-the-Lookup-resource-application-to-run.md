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
### Set up LpPhBkWebApp