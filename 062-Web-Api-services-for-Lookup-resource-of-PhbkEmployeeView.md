#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)

## Notes
- We need to generate each Web Api service twice. The first time is for modeling. (The `Wizard's repo` for `PhbkDbContext` will be updated). The second time is for production. (The `Wizard's repo` for `LpEmpPhBkContext` will be updated). We can not copy/paste from one repo to another. Entities declared for `PhbkDbContext`-repo differ from those which are defined for `LpEmpPhBkContext`-repo. Some foreign keys for entities of `LpEmpPhBkContext`-repo were removed. 

## Steps required to accomplish the task
### Web Api Services for Modeling repo
