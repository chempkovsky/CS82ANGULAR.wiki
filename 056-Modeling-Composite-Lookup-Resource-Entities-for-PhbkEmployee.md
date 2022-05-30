#### [ Notes ](#Notes)
#### [ Lookup dictionaries ](#Lookup-dictionaries)
- [ Lookup dictionary for EmpLastName ](#Lookup-dictionary-for-EmpLastName)

## Notes
- We say that a **Lookup Resource** is **Composite** if it has more than one search property.
- We are going to create a **lookup resource** for three scalar properties:
  - `EmpLastName`
  - `EmpFirstName`
  - `EmpSecondName`
- the end user can define a partial filter 
  - for one prop: `EmpLastName`
  - for two prop: `EmpLastName` and `EmpFirstName`
- According to the [requirements 033](https://github.com/chempkovsky/CS82ANGULAR/wiki/033-Problem-with-full-table-scan) we need to create three **lookup dictionary**-table and two **lookup refs**-table. (The number of the **lookup refs**-tables depends on the number of the foreign keys)
- each dictionary table table 
  - should have two columns:
    - row id column with a primary key on it
    - data column with a unique key on it
    - the name of the data column must be the same as column name of the `PhbkEmployee`-table
- Naming prefix for the **lookup dictionary**-tables will be `Lpd` (which means lookup dictionary)
- Naming prefix for the **lookup refs**-tables will be `Lpr` (which means lookup refs)

## Lookup dictionaries
### Lookup dictionary for EmpLastName
- `LpdEmpLastName` will be the name of the dictionary table

<details>
  <summary>Click to show the code</summary>

````csharp
````
</details>