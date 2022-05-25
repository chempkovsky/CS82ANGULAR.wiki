#### [ When the current implementation is useful ](#When-the-current-implementation-is-useful)
#### [ When the current implementation is useless ](#When-the-current-implementation-is-useless)
#### [ Suitable approach ](#Suitable-approach)
#### [ Current implementation ](#Current-implementation)
#### [ Separate lookup resource as a solution ](#Separate-lookup-resource-as-a-solution)

## When the current implementation is useful
- Sql-query, which requires full table scan is not a problem for a short tables (for tables with few rows). 
- It's not that bad for a workgroup level app, where the number of users is not so big (one hundred or so).

## When the current implementation is useless
- For tables with a huge number of rows, such a requests become time consuming. The second disadvantage is that requests require more server resources. 
- For an enterprise-level application (with a large number of users), queries that require a full table scan should be avoided altogether.

## Suitable approach
- The only suitable approach is to use primary or unique keys or indexes with high selectivity. It is known that the cost of using indexes on columns with low selectivity can be the same or even higher than with a full table scan.

## Current implementation
- For the `PhoneType` ([007](https://github.com/chempkovsky/CS82ANGULAR/wiki/007-First-entity:-PhoneType) - [018.1](https://github.com/chempkovsky/CS82ANGULAR/wiki/018.1-Navigation-aware-typescript-components-for-the-First-View-(Material-UI))) we applied a full‑table scan. and It is a correct approach, since the table has a few rows.
- For the `PhbkEnterprise` ([020](https://github.com/chempkovsky/CS82ANGULAR/wiki/020-Second-entity:-Enterprise) - [025.1](https://github.com/chempkovsky/CS82ANGULAR/wiki/025.1-Navigation-aware-typescript-components-for-the-Second-View-(Material-UI))) we declare additional unique index. We assume that this table will have a huge number of rows. Sql queries on primary or unique key do not affect application performance. After security is implemented, we'll show you how to deny full scan requests for this table.

- For the `PhbkDivision` ([027](https://github.com/chempkovsky/CS82ANGULAR/wiki/027-Entity-with-ForeignKey-:-Division)-[032.1](https://github.com/chempkovsky/CS82ANGULAR/wiki/032.1-Navigation-aware-typescript-components-for-the-Third-View-(Material-UI))) we can not applied a full‑table scan and we can not declaring additional unique indexes. We assume that this table will have a huge number of rows. For illustration purpose, please compare available filters when the component is used in `along mode` and in `one-to-many` mode. Filtering by primary key is not available in `one-to-many` mode. 

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki33s01.png)
</details>

- Suppose, the `Divisions`-table has more than one foreign key and suppose, we need to implement filtering by Division Name in one-to-many mode. 
  - For each possible combination of foreign keys we need to create a separate index. 
  - Of course, it can not be a solution.


## Separate lookup resource as a solution
- To solve the problem mentioned above, we need a separate lookup resource for tables that have foreign keys or low selectivity columns, but these columns are required to be used for filtering or even for any table you like.
- Let us formulate the requirements for such a lookup resource for the **given** table
  - It must be implemented as a set of separate tables (even on the separate SQL-server)
  - It accepts only queries by unique or primary key
  - It should implement preliminary queries (Typeahead or Autocomplete)
  - The final query to the lookup resource should return the list of the primary keys of the **given** table for which lookup resource is created
  - It should be updated automatically in async mode
