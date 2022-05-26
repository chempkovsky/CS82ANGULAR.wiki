#### [ Notes ](#Notes)

## Notes
- According to the [requirements 033](https://github.com/chempkovsky/CS82ANGULAR/wiki/033-Problem-with-full-table-scan) we need to create one of more **lookup dictionary**-table and one **lookup refs**-table per **Lookup Resource**.
- for `PhbkDivisionView`-View we are going to create lookup resource for only one **scalar property** which is `DivisionName`. So the list of **lookup dictionaries** will consist of only one table.
- for `PhbkDivisionView`-View we are going to create one **Lookup Resource** for the `Along`-mode and one one **Lookup Resource** for the `one-to-many`-mode. So the list of **lookup refs**-tables will consist of two tables.
- since this is **Modeling** Lookup Resource, each created code fragment must be inside  `#if (!NOTMODELING) ... #endif`-operators. In other words, these are pseudo-constructs that play the role of the Wizard's hints.
- Naming prefix for the **lookup dictionary**-tables will be `Lpd` (which means lookup dictionary)
- Naming prefix for the **lookup refs**-tables will be `Lpr` (which means lookup refs)

