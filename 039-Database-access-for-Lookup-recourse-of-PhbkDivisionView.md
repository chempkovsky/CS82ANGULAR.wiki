#### [ Notes ](#Notes)

## Notes
- In the [article 035](https://github.com/chempkovsky/CS82ANGULAR/wiki/035-Modify-DBContext-for-the-Modeling-Lookup-Resource-of-PhbkDivision) we created tree Entities, but at the end we removed them from the project. Those Entities were used more the modeling only.
- Now it's time to create the entities and DbContext that will be used by the **lookup resource** to access the database.
  - `LpPhBkEntity`-project will be used for the entities
  - `LpPhBkContext`-project will be used for DbContext
- We are going to create additional DbContext. 
  - A new `Wizard's Repo` will be created for such a DbContext as soon as we generate the first ViewModel for any newly declared entity.
- The names and scalar properties of the newly declared entities must be the same as those of the entities created for modeling.