#### [ Note ](#Note)
#### [ Localization ](#Localization)

### Note
- Repeat all the steps of the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/017.1-Typescript-Classes-for-the-First-View-(Material-UI))
#### Instead of
  - `01400-WebApiService.json`
  - `01420-SForm.json`
  - `01420-SForm.module.service.json`
  - `01500-Vform.json`
  - `01550-Vform.module.service.json`
  - `01502-Aform.json`
  - `01552-Aform.module.service.json`
  - `01504-Uform.json`
  - `01554-Uform.module.service.json`
  - `01506-Dform.json`
  - `01556-Dform.module.service.json`
  - `01600-Lform.json`
  - `01600-Lform.module.service.json`
#### You should use
  - `01400-AbpWebApiService.json`
  - `01420-SForm.abp.json`
  - `01420-SForm.module.service.abp.json`
  - `01500-Vform.abp.json`
  - `01550-Vform.module.service.abp.json`
  - `01502-Aform.abp.json`
  - `01552-Aform.module.service.abp.json`
  - `01504-Uform.abp.json`
  - `01554-Uform.module.service.abp.json`
  - `01506-Dform.abp.json`
  - `01556-Dform.module.service.abp.json`
  - `01600-Lform.abp.json` **do not generate this component!!!**
  - `01600-Lform.module.service.abp.json` **do not generate this component!!!**

### Localization
- After `01420-SForm.bootstrap.abp.json`-batch, close batch dialog and
  - select `01421-SForm.bootstrap.abp.json` and click next
  - select `SearchFormForView.abp.json.t4` and click next
  - **Do not save the generated content**, but copy the content in the clipboard

````
//
// Do not save this file. But copy the content and paste into abp translation file.eng
//

    "firstapp::PhbkPhoneTypeDto:PluralTitle": "Phone Types",
        
    "firstapp::PhbkPhoneTypeDto:Id": "Phone Type Id",
        
    "firstapp::PhbkPhoneTypeDto:PhoneTypeName": "Phone Type Name",
        
    "firstapp::PhbkPhoneTypeDto:PhoneTypeDesc": "Phone Type Description",
        
    "firstapp::PhbkPhoneTypeDto:ConcurrencyStamp": "Concurrency Stamp",
    "CmSt::FullScan": "full scan",
    "firstapp::PhbkPhoneTypeDto:ScanByPrimary": "filter by Primary",
    "CmSt::FltNtAppl": "Could not apply filter as not all attributes are set",
````
