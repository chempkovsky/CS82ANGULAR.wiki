#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Fourth page of the Wizard ](#Fourth-page-of-the-Wizard)
- [ Fifth page of the Wizard ](#Fifth-page-of-the-Wizard)

## Notes
- Everything is ready to create a new version of the Web Api service for PhbkDivisionView. 
  - According to the [requirements 033](https://github.com/chempkovsky/CS82ANGULAR/wiki/033-Problem-with-full-table-scan) **Lookup resource** should be updated automatically in async mode. Thus, the new version of the PhbkDivisionView Web Api service additionally needs to send data to the Service Bus.

### Steps required to accomplish the task
- please repeat all the steps of the [article 030](https://github.com/chempkovsky/CS82ANGULAR/wiki/030-Third-Web-Api-Service-(Division)) until fourth page of the Wizard.

#### Fourth page of the Wizard
- On the Fourth page of the Wizard we choose `DefaultWebApiServiceWithMassTransit.Core.cs.t4` T4-template to generate the code. Click `Next`-button.

#### Fifth page of the Wizard
- repeat the steps described in the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/011-First-Web-Api-Service-(PhoneType)#fifth-page-of-the-wizard)

The `PhbkDivisionViewWebApiController.cs` will be recreated in the `Controllers`-folder of the `PhBkWebApp.csproj`-project
