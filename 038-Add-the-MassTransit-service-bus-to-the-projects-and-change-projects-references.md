#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Command Prompt ](#Command-Prompt)
- [ Add MassTransit package to PhBkControllers project ](#Add-MassTransit-package-to-PhBkControllers-project)
- [ Add MassTransit package to LpPhBkControllers project ](#Add-MassTransit-package-to-LpPhBkControllers-project)
- [ Add MassTransit RabbitMQ package to PhBkWebApp project ](#Add-MassTransit-RabbitMQ-package-to-PhBkWebApp-project)
- [ Add MassTransit RabbitMQ package to LpPhBkWebApp project ](#Add-MassTransit-RabbitMQ-package-to-LpPhBkWebApp-project)
- [ Add LpPhBkViews reference to LpPhBkWebApp project ](#Add-LpPhBkViews-reference-to-PhBkControllers-project)
- [ Add PhBkViews reference to LpPhBkViews project ](#Add-PhBkViews-reference-to-LpPhBkViews-project)

## Notes
- RabbitMq will be used for asynchronous interservice communication.
- [MassTransit service bus](https://masstransit-project.com/) plays the role of abstraction layer
  - MassTransit is free
  - MassTransit is carefully documented
  - MassTransit supports RabbitMq clusters.
  - MassTransit [supports](https://masstransit-project.com/releases/v7.1.8.html#resolved-issues) Quorum Queues (`.SetQuorumQueue()`-method)

## Steps required to accomplish the task
#### Command Prompt
- run **Command Prompt** and make `E:\Development\PhonebookSolution` folder active
````
C:\>e:
e:\>cd E:\Development\PhonebookSolution
E:\Development\PhonebookSolution>
````

#### Add MassTransit package to PhBkControllers project
````
dotnet add PhBkControllers/PhBkControllers.csproj package MassTransit
````

#### Add MassTransit package to LpPhBkControllers project
````
dotnet add LpPhBkControllers/LpPhBkControllers.csproj package MassTransit
````

#### Add MassTransit RabbitMQ package to PhBkWebApp project
````
dotnet add PhBkWebApp/PhBkWebApp.csproj package MassTransit.RabbitMQ
````

#### Add MassTransit RabbitMQ package to PhBkWebApp project
````
dotnet add LpPhBkWebApp/LpPhBkWebApp.csproj package MassTransit.RabbitMQ
````

#### Add LpPhBkViews reference to LpPhBkWebApp project
````
dotnet add PhBkControllers/PhBkControllers.csproj reference LpPhBkViews/LpPhBkViews.csproj
````

#### Add PhBkViews reference to LpPhBkViews project
````
dotnet add LpPhBkViews/LpPhBkViews.csproj reference PhBkViews/PhBkViews.csproj
````
