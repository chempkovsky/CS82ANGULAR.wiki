#### [ Notes ](#Notes)

#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Pull Docker image ](#Pull-Docker-image)
- [ Run Docker image ](#Run-Docker-image)
#### [ Final Docker Image ](#Final-Docker-Image)


## Notes
- read the article [Quickstart: Run SQL Server Linux container images with Docker](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-ver15&pivots=cs1-cmd)


### Pull Docker image
- run the command
````
docker pull mcr.microsoft.com/mssql/server:2019-latest
````

### Run Docker image
````
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=myPss@wrd" ^
   -p 1433:1433 --name sql-phone-dictionary --hostname HyperW10 ^
   -d mcr.microsoft.com/mssql/server:2019-latest  
````

## Final Docker Image
- run the command
````
docker pull mcr.microsoft.com/mssql/server:2019-latest
````
