#### [ Two aspects ](#Two-aspects)
#### [ Notes ](#Notes)

### Two aspects
Security has two aspects: Authentication and Authorization

### Notes
- As we wrote [above](https://github.com/chempkovsky/CS82ANGULAR/wiki/101-Security:-Authentication.-Server-Side.) Microsof `IdentityDbContext` will be used to implement individual user accounts.
  - The first thing to note is the lack of a user interface for **managing user data**.
  - The second thing is the [permissions](https://github.com/chempkovsky/CS82ANGULAR/wiki/102-Security:-Authorization.-Client-Side.#Notes) which Angular project should receive right after login.
    - Again, we don't have a store for such permissions, and we don't have a Web API service that sends permissions to the client side.
- User interface for **managing user data** should include Admin pages which 
  - list the users
    - modify the users data
  - list the app roles
    -  modify role assignment for the selected user
- Storage for `permissions` should include Admin pages which 
  - list all [DTOs](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#definition) defined in the app
  - assign permission bitmask for the pair of the given role and the given [DTO](https://github.com/chempkovsky/CS82ANGULAR/wiki/010-First-View-(PhoneType).-Wizard-repository.#definition)
    - permission bitmask consists of the permission bits
      - BIT0: can display the list of items (Sform-derived components)
      - BIT1: can Add item 
      - BIT2: can Update item 
      - BIT3: can Delete item 
      - BIT4: can apply full scan filtering
