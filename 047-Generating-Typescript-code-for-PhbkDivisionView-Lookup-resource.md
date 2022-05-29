#### [ Notes ](#Notes)
- [ LpdDivisionView ](#LpdDivisionView)
  - [ create folders for LpdDivisionView ](#create-folders-for-LpdDivisionView)
  - [ 01100 Interfaces batch for LpdDivisionView ](#01100-Interfaces-batch-for-LpdDivisionView)
- [ LprDivision01View ](#LprDivision01View)
- [ LprDivision02View ](#LprDivision02View)

## Notes
- We need to generate Interfaces, Services and Datasources for
  - LpdDivisionView
  - LprDivision01View
  - LprDivision02View
- we must use `PhbkDbContext`-Dbcontext to run generators. 
- For PhbkDivisionView we must regenerate
  - intefaces
  - services
  - Sform

## Steps required to accomplish the task
### LpdDivisionView
#### create folders for LpdDivisionView
- read the [016 Naming the folders](https://github.com/chempkovsky/CS82ANGULAR/wiki/016-Naming-the-folders) article as a reminder. Create two subfolders
  - `app/components/lpd-division-view`
  - `app/services/lpd-division-view`
#### 01100 Interfaces batch for LpdDivisionView
- read [01 Generating interfaces](https://github.com/chempkovsky/CS82ANGULAR/wiki/017.1-Typescript-Classes-for-the-First-View-(Material-UI)#01-Generating-interfaces)  as a reminder.
- applying similar steps generate interfaces
  - folder: `app/components/lpd-division-view`
  - dbcontext: `PhbkDbContext` (**NOT** `LpPhbkDbContext`!!!)
  - View: `LpdDivisionView`
  - batch: `01100-Interfaces.json`