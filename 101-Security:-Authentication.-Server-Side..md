#### [ Two aspects ](#Two-aspects)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Database context ](#Database-context)
- [ appsettings json file ](#appsettings-json-file)
- [ Program file of PhBkWebApp app ](#Program-file-of-PhBkWebApp-app)
- [ Account controller Dto ](#Account-controller-Dto)
  - [ Run JavaScript Wizard for Dto ](#Run-JavaScript-Wizard-for-Dto)
    - [ First page for Dto ](#First-page-for-Dto)
    - [ Second page for Dto ](#Second-page-for-Dto)
    - [ Third page for Dto ](#Third-page-for-Dto)
    - [ Fourth page for Dto ](#Fourth-page-for-Dto)
    - [ Batch Actions Dialog for Dto ](#Batch-Actions-Dialog-for-Dto)
- [ Account controller ](#Account-controller)
  - [ Run JavaScript Wizard ](#Run-JavaScript-Wizard)
    - [ First page ](#First-page)
    - [ Second page ](#Second-page)
    - [ Third page ](#Third-page)
    - [ Fourth page ](#Fourth-page)
    - [ Batch Actions Dialog ](#Batch-Actions-Dialog)
  - [ Modify controller ](#Modify-controller)

### Two aspects
Security has two aspects: Authentication and Authorization

### Steps required to accomplish the task
#### Database context
- There is no special t4 script to generate code for the Security Database context, because we will use the `IdentityDbContext` implementation of Microsoft.
- **Reminder:** We have already added the reference to the  [Microsoft.AspNetCore.Identity.EntityFrameworkCore](https://github.com/chempkovsky/CS82ANGULAR/wiki/004-CREATING-PROJECTS-TO-START-DEVELOPMENT-for-(Material-UI)#webapi-project) package.
- Create `AspNetReg`-folder in the `PhBkContext.csproj`-project
- Add `AspNetRegistrationDbContext`-class to `AspNetReg`-folder of the `PhBkContext.csproj`-project
- Modify the file as follows:
````csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

namespace PhBkContext.AspNetReg
{
    public class AspNetRegistrationDbContext : IdentityDbContext<IdentityUser>
    {
        public AspNetRegistrationDbContext(DbContextOptions<AspNetRegistrationDbContext> options) : base(options)
        {
            Database.EnsureCreated();
        }
        protected override void OnModelCreating(ModelBuilder builder)
        {
            base.OnModelCreating(builder);
        }

    }
}
````

#### appsettings json file
- Add `AspNetRegConnection`-item in the `ConnectionStrings`-secion of the `appsettings.json`- file
- Add `JWT`-section to the `appsettings.json`- file
````json
  "ConnectionStrings": {
    "PhBkConnection": "Data Source=SVR2016SQL2017;Initial Catalog=PhBkDbDef;Persist Security Info=True;User ID=sa;Password=your_password_here",
    "AuthConnection": "Data Source=SVR2016SQL2017;Initial Catalog=PhBkDbAuth;Persist Security Info=True;User ID=sa;Password=your_password_here",
    "AspNetRegConnection": "Data Source=SVR2016SQL2017;Initial Catalog=PhBkAspNet;Persist Security Info=True;User ID=sa;Password=your_password_here"
  },
  "JWT": {
    "ValidAudience": "PhBkAudience",
    "ValidIssuer": "PhBkIssuer",
    "Secret": "JWTAuthenticationHIGHsecuredPasswordVVVp1OH7Xzyr"
  }
````

#### Program file of PhBkWebApp app
- **Reminder:** We have already added the reference to the  [Microsoft.AspNetCore.Identity.EntityFrameworkCore](https://github.com/chempkovsky/CS82ANGULAR/wiki/004-CREATING-PROJECTS-TO-START-DEVELOPMENT-for-(Material-UI)#webapi-project) package.
- **Reminder:** We have already added the reference to the  [Microsoft.AspNetCore.Authentication.JwtBearer](https://github.com/chempkovsky/CS82ANGULAR/wiki/004-CREATING-PROJECTS-TO-START-DEVELOPMENT-for-(Material-UI)#webapi-project) package.
- Open `Program.cs`-file of the `PhBkWebApp`-project
  - Add configurations for `AspNetRegistrationDbContext`-context
  - Add configurations for AspNetIdentity

````csharp
...
using Microsoft.AspNetCore.Identity;
using PhBkContext.AspNetReg;
...

var builder = WebApplication.CreateBuilder(args);
...
ConfigurationManager configuration = builder.Configuration;
...

#region authentification
builder.Services.AddDbContext<AspNetRegistrationDbContext>(options =>
    options.UseSqlServer(configuration.GetConnectionString("AspNetRegConnection")));
builder.Services.AddIdentity<IdentityUser, IdentityRole>()
    .AddEntityFrameworkStores<AspNetRegistrationDbContext>().AddDefaultTokenProviders();
builder.Services.AddAuthentication(options => {
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultScheme = JwtBearerDefaults.AuthenticationScheme;
}).AddJwtBearer(options => {
    options.SaveToken = true;
    options.RequireHttpsMetadata = true;
    options.TokenValidationParameters = new TokenValidationParameters() {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidAudience = configuration["JWT:ValidAudience"],
        ValidIssuer = configuration["JWT:ValidIssuer"],
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(configuration["JWT:Secret"]))
    };
});
builder.Services.AddHttpContextAccessor();
#endregion

...
var app = builder.Build();
````

- In the file `Program.cs`-file of the `PhBkWebApp`-project insert the following code below the `var app = builder.Build();`-line

````csharp
var app = builder.Build();
...
#region authentification
app.UseAuthentication();
#endregion
app.UseAuthorization();
````
- read [Middleware order](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-6.0#middleware-order) article as reminder.

#### Account controller Dto
- We need to define data structures which `Account controller` sends to clients and receives from the clients
- Create `AspNetReg`-folder in the PhBkViews.csproj-project

##### Run JavaScript Wizard for Dto
 - right click `AspNetReg`-folder of the `PhBkViews.csproj`-project
   - select `JavaScript Wizard`-menu item

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s10.png)
</details>

###### First page for Dto
- click `Next`-button on the first page

###### Second page for Dto
- Select `PhbkContext`-project and `PhbkDbContext`-context and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s01.png)
</details>

###### Third page for Dto
- Select `==Context==` and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s03.png)
</details>


###### Fourth page for Dto
- Click `Batch processing`-button
  - `Batch Actions`-dialog will be shown

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s04.png)
</details>

###### Batch Actions Dialog for Dto
- select `00370-AspNetRegistration.json`- batch script and click start
  - four files will be created
- close dialog and close the Wizard
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s11.png)
</details>


#### Account controller
- Now we need the WebApi controller which implements login, register user, change password

##### Run JavaScript Wizard
 - right click `Controllers`-folder of the `PhBkControllers.csproj`-project
   - select `JavaScript Wizard`-menu item

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s01.png)
</details>

###### First page
- click `Next`-button on the first page

###### Second page
- Select `PhbkContext`-project and `PhbkDbContext`-context and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s01.png)
</details>

###### Third page
- Select `==Context==` and click `Next`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s03.png)
</details>

###### Fourth page
- Click `Batch processing`-button

<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s04.png)
</details>

###### Batch Actions Dialog
- select `00380-AspNetAccountController.json`- batch script and click start
  - four files will be created
- close dialog and close the Wizard
<details>
  <summary>Click to show the picture</summary>

![project structure](https://github.com/chempkovsky/CS82ANGULAR/blob/master/img/imgwiki102s05.png)
</details>


##### Modify controller
- It's for `Demo` only.
- open the `Controllers/accountcontroller.cs`-file  of the `PhBkControllers.csproj`-project
  - Add the following method into the body of the class
  - current method adds two users
    - `admin@gmail.com` with a password `5Admin@gmail.com` and `AdminRole`-role
    - `guest@gmail.com` with a password `5Guest@gmail.com` and `GuestRole`-role
````csharp
        private async Task CreateAdminAndGuest()
        {
            IdentityUser adminUser = await _userManager.FindByNameAsync("admin@gmail.com");
            if (adminUser != null) return;
            adminUser = new() {
                Email = "admin@gmail.com",
                SecurityStamp = Guid.NewGuid().ToString(),
                UserName = "admin@gmail.com"
            };

            IdentityResult result = await _userManager.CreateAsync(adminUser, "5Admin@gmail.com");
            if (!result.Succeeded) return;

            if (!await _roleManager.RoleExistsAsync("AdminRole")) await _roleManager.CreateAsync(new IdentityRole("AdminRole"));
            if (!await _roleManager.RoleExistsAsync("GuestRole")) await _roleManager.CreateAsync(new IdentityRole("GuestRole"));


            if (await _roleManager.RoleExistsAsync("AdminRole"))
            {
                await _userManager.AddToRoleAsync(adminUser, "AdminRole");
            }

            IdentityUser guestUser = await _userManager.FindByNameAsync("guest@gmail.com");
            if (guestUser != null) return;
            guestUser = new() {
                Email = "guest@gmail.com",
                SecurityStamp = Guid.NewGuid().ToString(),
                UserName = "guest@gmail.com"
            };
            result = await _userManager.CreateAsync(guestUser, "5Guest@gmail.com");
            if (!result.Succeeded) return;

            if (await _roleManager.RoleExistsAsync("GuestRole"))
            {
                await _userManager.AddToRoleAsync(guestUser, "GuestRole");
            }
        }
````
- modify `Register`-method of the controller
  - Add `await CreateAdminAndGuest();`-line as a first line of method. (It's for Demo)

````csharp
        [HttpPost]
        [Route("api/[controller]/register")]
        public async Task<IActionResult> Register([FromBody] registerbindingmodel model)
        {
            await CreateAdminAndGuest();
            ...
        }
````