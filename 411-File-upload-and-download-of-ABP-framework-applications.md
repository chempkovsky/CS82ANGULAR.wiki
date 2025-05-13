##### [ Note ](#Note)
##### [ Entity ](#Entity)
##### [ Modify DBContext ](#Modify-DBContext)
##### [ Dto ](#Dto)
##### [ Web Api ](#Web-Api)

##### Note
- To work with files, it is enough to declare an entity with a property of the `string`-type and `[DataType(DataType.Upload)]`-attribute. This property will be used to story a file-name in the database. 
- The first important requirement is that this property must be part of the primary key, since it is not possible to create two files with the same name in the repository (for instabce, in the same folder of the file system).
- Secondly, you cannot define the `update` method. The only `add` and `delete` methods are implemented.

##### Entity
- In the `Phbk` folder of the `rupbes.firstapp.Domain.csproj` project, create a class as shown below. We have composite primary key which inludes `FlNm`.

````csharp
using System;
using System.ComponentModel.DataAnnotations;
using Volo.Abp.Auditing;
using Volo.Abp.Domain.Entities;
using Volo.Abp.MultiTenancy;

namespace rupbes.firstapp.Phbk
{
    public class PhbkFile : BasicAggregateRoot, IMultiTenant, IHasConcurrencyStamp
    {
        [Display(Description = "File Id", Name = "File Id", Prompt = "Enter File Id", ShortName = "File Id")]
        [Required]
        public virtual int FileId { get; protected set; } = default!;

        [Display(Description = "File Name", Name = "File Name", Prompt = "Enter File Name", ShortName = "File Name")]
        [StringLength(72, MinimumLength = 1, ErrorMessage = "Invalid")]
        [DataType(DataType.Upload)]
        [Required]
        public virtual string FlNm { get; protected set; } = default!;

        [DisableAuditing]
        [Display(Description = "Concurrency Stamp", Name = "Concurrency Stamp", Prompt = "Enter Concurrency Stamp", ShortName = "Concurrency Stamp")]
        [StringLength(40, MinimumLength = 0, ErrorMessage = "Invalid")]
        [Required]
        [ConcurrencyCheck]
        public virtual string ConcurrencyStamp { get; set; } = default!;

        [Display(Description = "Tenant id", Name = "Tenant Id", Prompt = "Enter Tenant Id", ShortName = "Tenant Id")]
        public virtual Guid? TenantId { get; protected set; }

        public PhbkFile() : base()
        {
            ConcurrencyStamp = Guid.NewGuid().ToString("N");
        }

        public PhbkFile(int fileId, string flNm) : base()
        {
            FileId = fileId;
            FlNm = flNm;
            ConcurrencyStamp = Guid.NewGuid().ToString("N");
        }

        public override object[] GetKeys()
        {
            return new object[] { FileId, FlNm };
        }

    }
}
````

##### Modify DBContext
- Repeat the steps of the [403 Modify DBContext for the first entity (PhoneType)](https://github.com/chempkovsky/CS82ANGULAR/wiki/403-Modify-DBContext-for-the-first-entity-(PhoneType)). `OnModelCreating` must be as follows:

````csharp
    protected override void OnModelCreating(ModelBuilder builder)
    {

#if (!NOTMODELING)
        builder.Entity<PhbkFile>().HasKey(p => new { p.FileId, p.FlNm });
        builder.Entity<PhbkPhoneType>().HasKey(p => p.Id);
#endif
        base.OnModelCreating(builder);
        /* Include modules to your migration db context */
        builder.ConfigurePermissionManagement();
        builder.ConfigureSettingManagement();
        builder.ConfigureBackgroundJobs();
        builder.ConfigureAuditLogging();
        builder.ConfigureFeatureManagement();
        builder.ConfigureIdentity();
        builder.ConfigureOpenIddict();
        builder.ConfigureTenantManagement();
        builder.ConfigureBlobStoring();
        /* Configure your own tables/entities inside here */
        //builder.Entity<YourEntity>(b =>
        //{
        //    b.ToTable(firstappConsts.DbTablePrefix + "YourEntities", firstappConsts.DbSchema);
        //    b.ConfigureByConvention(); //auto configure for the base class props
        //    //...
        //});
        builder.ConfigurefirstappDbContext();
    }
````

- `ConfigurefirstappDbContext` must be as follows:
````csharp
    public static class firstappDbContextCreatingExtensions
    {
        public static void ConfigurefirstappDbContext(
            this ModelBuilder builder)
        {
            Check.NotNull(builder, nameof(builder));

            builder.Entity<PhbkPhoneType>(b =>
            {
                b.ToTable(firstappConsts.DbTablePrefix + "PhbkPhoneTypes", firstappConsts.DbSchema);
                b.ConfigureByConvention(); //auto configure for the base class props
                                           //...
                builder.Entity<PhbkPhoneType>().HasKey(p => p.Id);
            });
            builder.Entity<PhbkFile>(b =>
            {
                b.ToTable(firstappConsts.DbTablePrefix + "PhbkFiles", firstappConsts.DbSchema);
                b.ConfigureByConvention(); //auto configure for the base class props
                                           //...
                builder.Entity<PhbkFile>().HasKey(p => new { p.FileId, p.FlNm });
            });
        }
    }
````

##### Dto
- Repeat the steps of the [404 First View (PhoneType). Wizard repository](https://github.com/chempkovsky/CS82ANGULAR/wiki/404-First-View-(PhoneType).-Wizard-repository.) 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki411s01.png)
</details>

##### Web Api
- Repeat the steps of the [405 First Web Api Service (PhoneType)](https://github.com/chempkovsky/CS82ANGULAR/wiki/405-First-Web-Api-Service-(PhoneType)) 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki411s02.png)
</details>

- After generation code open the file `PhbkFileDtoWebApiController.cs`. At the begining of the file you will find the instructions:
````csharp
/*
...

  // == 3 ==
  // read this: https://docs.abp.io/en/abp/latest/Blob-Storing
  // 3.1. add "Volo.Abp.BlobStoring" package to the ".csproj"-file
  // 3.2. add [DependsOn(typeof(AbpBlobStoringModule))] to the ABP module class inside your project.
  // create a class  "PhbkFileDtoBlobContainer" like seen
  //
    [BlobContainerName("phbk-file-dto")]
    public class PhbkFileDtoBlobContainer {}
    


  // 3.3.create this class in the same folder as for the "PhbkFileDtoService"-class
  // 3.3.in the project XXX.HttpApi.Host.csproj
  //        in the module class 
  //           in the "ConfigureServices"-method write something like seen below:

    public override void ConfigureServices(ServiceConfigurationContext context)
    {
...
        Configure<AbpBlobStoringOptions>(options =>
        {
            options.Containers.Configure("phbk-file-dto", container =>
            {
                container.IsMultiTenant = false; // or true
                container.UseFileSystem(fileSystem =>
                {
                    fileSystem.BasePath = "C:\\temp\phbk-file-dto"; // or any folder you like or use something like this configuration["AbpBlobStoringOptions:PhbkFileDto"]
                });
            });
        });

...
    }  
*/
````

So in the `Controllers`-folder of the `rupbes.firstapp.HttpApi.csproj`-project create a class:
````csharp
using Volo.Abp.BlobStoring;

namespace rupbes.firstapp.Controllers
{
    [BlobContainerName("phbk-file-dto")]
    public class PhbkFileDtoBlobContainer { }
}
````

- In the `ItemGroup` of `rupbes.firstapp.HttpApi.csproj`-project add a reference onto `Volo.Abp.BlobStoring`-package. In our case it is `Version="9.1.0"`. Make sure to install the correct version of the package, as the version may be different in your case. It depends on the version of abp installed on your computer.

````xml
  <ItemGroup>
    <PackageReference Include="Volo.Abp.PermissionManagement.HttpApi" Version="9.1.0" />
    <PackageReference Include="Volo.Abp.FeatureManagement.HttpApi" Version="9.1.0" />
    <PackageReference Include="Volo.Abp.SettingManagement.HttpApi" Version="9.1.0" />

    <PackageReference Include="Volo.Abp.BlobStoring" Version="9.1.0" />
  </ItemGroup>
````

- Modify `DependsOn`-attribute of the `firstappHttpApiModule`-class of the `rupbes.firstapp.HttpApi.csproj`-project
````csharp
 [DependsOn(
...
    typeof(AbpBlobStoringModule)
    )]
public class firstappHttpApiModule : AbpModule
...
````

- In the `ItemGroup` of `rupbes.firstapp.HttpApi.Host.csproj` add a reference onto `Volo.Abp.BlobStoring.FileSystem`-package. 

````xml
  <ItemGroup>
    <PackageReference Include="Volo.Abp.AspNetCore.MultiTenancy" Version="9.1.0" />
    <PackageReference Include="Volo.Abp.Autofac" Version="9.1.0" />
    <PackageReference Include="Volo.Abp.AspNetCore.Serilog" Version="9.1.0" />
    <PackageReference Include="Volo.Abp.Swashbuckle" Version="9.1.0" />

    <PackageReference Include="Volo.Abp.BlobStoring.FileSystem" Version="9.1.0" />
  </ItemGroup>
````
- Modify `DependsOn`-attribute of the `firstappHttpApiHostModule`-class of the `rupbes.firstapp.HttpApi.Host.csproj`-project
````csharp
 [DependsOn(
...
    typeof(AbpBlobStoringFileSystemModule)
    )]
public class firstappHttpApiHostModule : AbpModule
...
````


Modify `ConfigureServices`-method of the `firstappHttpApiHostModule`-class of the `rupbes.firstapp.HttpApi.Host.csproj`-project
````csharp
    public override void ConfigureServices(ServiceConfigurationContext context)
    {
        var configuration = context.Services.GetConfiguration();
        var hostingEnvironment = context.Services.GetHostingEnvironment();

        if (!configuration.GetValue<bool>("App:DisablePII"))
        {
            Microsoft.IdentityModel.Logging.IdentityModelEventSource.ShowPII = true;
            Microsoft.IdentityModel.Logging.IdentityModelEventSource.LogCompleteSecurityArtifact = true;
        }

        if (!configuration.GetValue<bool>("AuthServer:RequireHttpsMetadata"))
        {
            Configure<OpenIddictServerAspNetCoreOptions>(options =>
            {
                options.DisableTransportSecurityRequirement = true;
            });
            
            Configure<ForwardedHeadersOptions>(options =>
            {
                options.ForwardedHeaders = ForwardedHeaders.XForwardedProto;
            });
        }

        ConfigureAuthentication(context);
        ConfigureUrls(configuration);
        ConfigureBundles();
        ConfigureConventionalControllers();
        ConfigureHealthChecks(context);
        ConfigureSwagger(context, configuration);
        ConfigureVirtualFileSystem(context);
        ConfigureCors(context, configuration);

// start of the modification
        Configure<AbpBlobStoringOptions>(options =>
        {
            options.Containers.Configure("phbk-file-dto", container =>
            {
                container.IsMultiTenant = false; // or true
                container.UseFileSystem(fileSystem =>
                {
                    fileSystem.BasePath = "C:\\temp\\phbk-file-dto"; // or any folder you like or use something like this configuration["AbpBlobStoringOptions:PhbkFileDto"]
                });
            });
        });
// end of the modification

    }
````