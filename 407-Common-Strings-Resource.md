#### [ Notes ](#Notes)
#### [ Common Strings Resource ](#Common-Strings-Resource)


##### Notes
- Open the `rupbes.firstapp\angular\src\app\shared\components\message-dialog\message-dialog.component.html`-file. Your will find the code like bellow:
````htm
<div class="modal-footer">
  <button type="button" class="btn btn-outline-secondary" (click)="onCancel()" cdkFocusInitial>{{ { key: 'CmSt::Cancel', defaultValue: 'Cancel' } | abpLocalization }}</button>
  <button type="button" class="btn btn-outline-secondary" (click)="onOk()">{{ { key: 'CmSt::Ok', defaultValue: 'Ok' } | abpLocalization }}</button>
</div>
````

- Or open the `rupbes.firstapp\angular\src\app\shared\components\uniq-service-filter\uniq-service-filter.component.ts`-file. Your will find the code like bellow:

````js
    ngOnInit(): void {
        this.onFilterDefsChanged();
        this.isOnInitCalled = true;
        this.cd.detectChanges();
        this.RmCurrFltItm =this.L.get({
          key: 'CmSt::RmCurrFltItm',
          defaultValue: "Remove current filter item",
        });
        this.ShowDtDlg =this.L.get({
          key: 'CmSt::ShowDtDlg',
          defaultValue: "Show date dialog",
        });
        this.FltVal =this.L.get({
          key: 'CmSt::FltVal',
          defaultValue: "Filter value",
        });
````

The code like 'CmSt::Ok' or code like 'CmSt::FltVal' require to introduce the second `Resource` instance.

##### Common Strings Resource
- In the `Localization`-folder of the `rupbes.firstapp.Domain.Shared.csproj`-project add the `CmStResource`-class as follows:
````csharp
using Volo.Abp.Localization;

namespace rupbes.firstapp.Localization
{
    [LocalizationResourceName("CmSt")]
    public class CmStResource
    {
    }
}
````

- In the `Localization`-folder of the `rupbes.firstapp.Domain.Shared.csproj`-project add the `CmSt`-subfolder
- In the `Localization\CmSt`-folder of the `rupbes.firstapp.Domain.Shared.csproj`-project add the files:
  - `en.json`
  - `ru.json`
  - ...
  - ...

- modify the `firstappDomainSharedModule.cs`-file of the `rupbes.firstapp.Domain.Shared.csproj`-project as follows:

````csharp
using rupbes.firstapp.Localization;
using Volo.Abp.AuditLogging;
using Volo.Abp.BackgroundJobs;
using Volo.Abp.FeatureManagement;
using Volo.Abp.Identity;
using Volo.Abp.Localization;
using Volo.Abp.Localization.ExceptionHandling;
using Volo.Abp.Validation.Localization;
using Volo.Abp.Modularity;
using Volo.Abp.PermissionManagement;
using Volo.Abp.SettingManagement;
using Volo.Abp.VirtualFileSystem;
using Volo.Abp.OpenIddict;
using Volo.Abp.BlobStoring.Database;
using Volo.Abp.TenantManagement;

namespace rupbes.firstapp;

[DependsOn(
    typeof(AbpAuditLoggingDomainSharedModule),
    typeof(AbpBackgroundJobsDomainSharedModule),
    typeof(AbpFeatureManagementDomainSharedModule),
    typeof(AbpPermissionManagementDomainSharedModule),
    typeof(AbpSettingManagementDomainSharedModule),
    typeof(AbpIdentityDomainSharedModule),
    typeof(AbpOpenIddictDomainSharedModule),
    typeof(AbpTenantManagementDomainSharedModule),
    typeof(BlobStoringDatabaseDomainSharedModule)
    )]
public class firstappDomainSharedModule : AbpModule
{
    public override void PreConfigureServices(ServiceConfigurationContext context)
    {
        firstappGlobalFeatureConfigurator.Configure();
        firstappModuleExtensionConfigurator.Configure();
    }

    public override void ConfigureServices(ServiceConfigurationContext context)
    {
        Configure<AbpVirtualFileSystemOptions>(options =>
        {
            options.FileSets.AddEmbedded<firstappDomainSharedModule>();
        });

        Configure<AbpLocalizationOptions>(options =>
        {
            options.Resources
                .Add<firstappResource>("en")
                .AddBaseTypes(typeof(AbpValidationResource))
                .AddVirtualJson("/Localization/firstapp");

            options.DefaultResourceType = typeof(firstappResource);

            // start adding custom code  
            options.Resources
                .Add<CmStResource>("en")
                .AddBaseTypes(typeof(AbpValidationResource))
                .AddVirtualJson("/Localization/CmSt");
            // end adding custom code  

        });

        Configure<AbpExceptionLocalizationOptions>(options =>
        {
            options.MapCodeNamespace("firstapp", typeof(firstappResource));
            // start adding custom code  
            options.MapCodeNamespace("CmSt", typeof(CmStResource));
            // end adding custom code  
        });
    }
}

````