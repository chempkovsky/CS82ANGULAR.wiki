#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Download RabbitMq ](#Download-RabbitMq)
- [ Windows specific Issues ](#Windows-specific-Issues)
  - [ Set RABBITMQ var ](#Set-RABBITMQ-var)
- [ Install RabbitMq ](#Install-RabbitMq)
- [ Available commands ](#Available-commands)
- [ Guest user ](#Guest-user)
- [ Virtual host ](#Virtual-host)
- [ Management plugin ](#Management-plugin)
- [ Setup RabbitMq ](#Setup-RabbitMq)
  - [ enable Management plugin ](#enable-Management-plugin)
## Notes
- As it was mentioned in the [article 038](https://github.com/chempkovsky/CS82ANGULAR/wiki/038-Add-the-MassTransit-service-bus-to-the-projects-and-change-projects-references), we are going to use RabbitMq as a transport for our MassTransit Service bus.
- Thus, RabbitMq must be installed and configured in our local or virtual network environment.
  - We will install RabbitMq in the Windows virtual machine.

## Steps required to accomplish the task
### Download RabbitMq
- go to the [official site](https://www.rabbitmq.com/download.html)
  - follow the instructions of the [page](https://www.rabbitmq.com/install-windows.html#downloads)

### Windows specific Issues
- Read the [article](https://www.rabbitmq.com/windows-quirks.html#non-ascii-paths).
- If you do using Chinese, ... ,Russian(our case) operation system we highly recommend to set `RABBITMQ_BASE` before you start installation process.
  - we had some problems with `pure default setting` for RabbitMq

#### Set RABBITMQ var
We need to set `RABBITMQ_BASE`-variable first
- open the `System`-page
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki44s01.png)
</details>

- Click `About` and click `Advanced system settings`. `System property`-dialog will be shown.
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki44s02.png)
</details>

- On the `System property`-dialog click `Environment variables`-button. `Environment variables`-dialog will be shown

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki44s03.png)
</details>

- On the `Environment variables`-dialog click `New`-button and set the path you like for the `RABBITMQ_BASE`-var. 
  - use `ASCII Characters` to define the path
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki44s04.png)
</details>

- we set `RABBITMQ_BASE`=`C:\RabbitMq`. You can define another path. 

### Install RabbitMq
- follow the instruction

### Available commands
- After installation finished click windows `Start`-button
  - Click Install service
  - Click Start service

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki44s05.png)
</details>

### Guest user
- Default `Guest`-user (with the passwword=`guest`) with admin privilege is the only available user. We can not use `Guest`-user to connect remotely to RabbitMq. 
  - So we need to create another user

### Virtual host
- Default RabbitMq Virtual host has a `/`-name. 
 - We will create additional Virtual host for our app.

### Management plugin
- Turning On Management plugin makes Web UI interface enabled. In many cases it simplifies RabbitMq Admin's life.

### Setup RabbitMq
#### enable Management plugin
- run [RabbitMq command prompt](#Available-commands)
- enable Management plugin with `rabbitmq-plugins enable rabbitmq_management`-command

````
C:\Program Files\RabbitMQ Server\rabbitmq_server-3.9.16\sbin>rabbitmq-plugins enable rabbitmq_management
Enabling plugins on node rabbit@SVR2016SQL2017:
rabbitmq_management
The following plugins have been configured:
  rabbitmq_management
  rabbitmq_management_agent
  rabbitmq_web_dispatch
Applying plugin configuration to rabbit@SVR2016SQL2017...
Plugin configuration unchanged.

C:\Program Files\RabbitMQ Server\rabbitmq_server-3.9.16\sbin>
````
- stop the [service](#Available-commands)
- start the [service](#Available-commands)

- here is a result
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki44s06.png)
</details>
