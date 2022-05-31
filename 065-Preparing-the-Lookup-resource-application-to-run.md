#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Set up LpPhBkWebApp ](#Set-up-LpPhBkWebApp)

- [ Set up PhBkWebApp ](#Set-up-PhBkWebApp)
## Notes
- Since, it's a demo project, we did not create separate WebApi app for the `PhbkEmployeeView` Lookup resource services, though it is highly recommended. 
  - instead, we created a separate Dbcontext for the `PhbkEmployeeView` Lookup resource
  - instead, we created a separate consumer
  - instead, we will create a separate copy of the Service Bus in the `LpPhBkWebApp`-app with a separate section in the `appsettings.json`.
- Having three "instead", it'll be very easy to migrate to the separate WebApi app for the `PhbkEmployeeView` Lookup resource services.
  - What projects need to be created was described in the article [034 CREATING LOOKUP RESOURCE PROJECTS](https://github.com/chempkovsky/CS82ANGULAR/wiki/034-CREATING-LOOKUP-RESOURCE-PROJECTS)
- Detailed comments about configuration have already been made in the [article 46](https://github.com/chempkovsky/CS82ANGULAR/wiki/046-Preparing-the-Lookup-resource-application-to-run#appsettings-for-LpPhBkWebApp)
- We do not describe step by step instructions in this article
  - the only information summary will be presented

### Set up LpPhBkWebApp
- the following elements must be added to the `appsettings.json` file
  - connection string for the `LpEmpPhBkContext`  dbcontext
  - `PhbkEmployeeViewExtForLkUpConf`-section to configure second instance of the Service Bus

