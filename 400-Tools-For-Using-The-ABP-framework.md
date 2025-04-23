### To start developing using the ABP framework, you will need the following programming tools:
- **Microsoft Visual Studio 2022** (community edition or higher) (https://visualstudio.microsoft.com/vs/)
- **Visual Studio Code** (https://code.visualstudio.com/)
- **NodeJs** (https://nodejs.org)
- **TypeScript** (npm install -g typescript)
- **Angular CLI** (npm install -g @angular/cli)
- **CS82ANGULAR** Visual Studio Extension (https://github.com/chempkovsky/CS82ANGULAR)
- It is highly recommended to install in your network or virtual environment the following software:
    - **MSSQL 2019** Developer Edition (Free Server)
    - **SQL Server Management Studio** 18.5 or higher (Free Studio)
- **.NET SDK** (https://dotnet.microsoft.com/en-us/download/dotnet/9.0)
- **EF Core CLI** (dotnet tool install --global dotnet-ef)
- **Yarn** (npm install --global yarn)
- **Apb Cli** (dotnet tool install -g Volo.Abp.Studio.Cli)
- **redis** (https://redis.io/)

### Install redis on Ubuntu Server 24.04.2 LTS.
- Login to the server as a user with sudo privileges
- run the commands:
````
sudo apt update
sudo apt upgrade
sudo apt install redis-server
````
- To display the redis server version, run the command:
````
redis-server --version
````

- here is a response
````
yury@edisnubuntu220402:~$ redis-server --version
Redis server v=7.0.15 sha=00000000:0 malloc=jemalloc-5.3.0 bits=64 build=3ec7bf4ec5bfafb8
````
