#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Entities ](#Entities)
- [ Dbcontext ](#Dbcontext)

Please, read the [article 104](https://github.com/chempkovsky/CS82ANGULAR/wiki/104-Security:-Server-Side-Authorization.-Entities-and-DbContext.) first.

## Steps required to accomplish the task
### Entities
- delete all files in the `Auth`-folder of the `PhBkEntity.csproj`-project
- repeat the [steps](https://github.com/chempkovsky/CS82ANGULAR/wiki/104-Security:-Server-Side-Authorization.-Entities-and-DbContext.#Entities), but
  - instead of `00040-AspNetEntitiesDev.json`-batch
  - run `00040-AspNetEntitiesProd.json`-batch
- **Note:** Only two files will be created

### Dbcontext
- delete all files in the `Auth`-folder of the `PhBkContext.csproj`-project
- repeat the [steps](https://github.com/chempkovsky/CS82ANGULAR/wiki/104-Security:-Server-Side-Authorization.-Entities-and-DbContext.#Dbcontext), but
  - instead of `00050-AspNetDbContextDev.json`-batch
  - run `00060-AspNetDbContextProd.json`-batch

