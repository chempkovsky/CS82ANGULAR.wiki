#### [ Notes ](#Notes)

## Notes
- According to the [requirements 033](https://github.com/chempkovsky/CS82ANGULAR/wiki/033-Problem-with-full-table-scan) Lookup Resource should be updated automatically in async mode.
  - This means that information about changing any row of `PhbkDivisionView` data must be sent to the `lookup resource`-service.
    - so our next goal is to define classes and interfaces that describe the structures to be send to the `lookup resource`-service.
    - it will be done with `JavaSripts`-Wizard. With `JavaSripts`-Wizard you can create (generate) not only Typescript files but the files of any type including C# files. At the time of saving the generated file `JavaSripts`-Wizard updates the **Wizard's repo**. 
      - Open  the [article 036](https://github.com/chempkovsky/CS82ANGULAR/wiki/036-Creating-Views-for-the-Modeling-Lookup-Resource-of-PhbkDivision). We created many Entities and modified the DbContext file. But in the end, we removed all modifications from the project with the `#if (!NOTMODELING) ... #endif`-operator. 
      - This activity looks too strange. But we solved two subtasks: first, we updated the **Wizard's repo** for further actions, and second, we documented the steps we took. Both aspects are extremely important. Moreover, the deleted entities code with minimal changes will be used later, because we need access to the database of the `lookup resource`. The minimum changes mentioned are the removal of extra foreign keys.