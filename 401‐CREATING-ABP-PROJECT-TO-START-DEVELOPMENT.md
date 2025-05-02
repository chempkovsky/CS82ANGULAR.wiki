#### [ Organizing folders ](#Organizing-folders)
#### [ Creating Project ](#Creating-Project)

### Organizing folders
This presentation explains how to create projects **for the client and server sides**.
- Let's start by organizing folders:
  - **Suppose**, the root folder name for all projects will be
     `E:\Development\rupbes.firstapp`

### Creating Project
- run **Command Prompt** and make `E:\Development\rupbes.firstapp` folder active
````
C:\>e:
e:\>cd E:\Development\rupbes.firstapp
E:\Development\rupbes.firstapp>
````

- create solution using **Abp CLI**
````
abp new rupbes.firstapp --template app --ui-framework angular --theme leptonx-lite --database-provider ef --database-management-system SqlServer --no-tests --connection-string "Data Source=SQLSRV\\MSSQL2019;Initial Catalog=firstapp;Persist Security Info=True;User ID=sa;Password=your_password_here;TrustServerCertificate=True"
````

- create solution using **Abp Studio**
  - Run Abp studio
  - Click New Solution
  - Click "Aplication (Layered)" 
    - Click Next
  - Name: rupbes.firstapp 
    - Enter Output folder: `E:\development`
    - Check the box "Create solution folder"
    - Click Next
  - Click "Angular"
    - Click Next
  - Click Choose EF 
    - Check the box "Create initial migration" 
    - Check the box "Run database migrator" 
    - Click Next
  - Click "Sql Server"
    - Connection string:      `Data Source=SQLSRV\MSSQL2019;Initial Catalog=firstapp;Persist Security Info=True;User ID=sa;Password=your_password_here;TrustServerCertificate=True`
    - Click Next  
  - Enable Multi-tenancy 
    - Click Next  
  - Click "LeptonX Light"
    - Click Next  
  - Uncheck the box "Include Tests"
  - Uncheck the box **"Setup as modular solution"**
  - After creating a project Right Click solution node and choose "Abp cli/install libs"

