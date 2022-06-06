#### [ Two aspects ](#Two-aspects)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Database context ](#Database-context)
- [ appsettings json file ](#appsettings-json-file)
- [ Program file of PhBkWebApp app ](#Program-file-of-PhBkWebApp-app)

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
- Add `AspNetConnection`-item in the `ConnectionStrings`-secion of the `appsettings.json`- file
- Add `JWT`-section to the `appsettings.json`- file
````json
  "ConnectionStrings": {
    "PhBkConnection": "Data Source=SVR2016SQL2017;Initial Catalog=PhBkDbDef;Persist Security Info=True;User ID=sa;Password=your_password_here",
    "AuthConnection": "Data Source=SVR2016SQL2017;Initial Catalog=PhBkDbAuth;Persist Security Info=True;User ID=sa;Password=your_password_here",
    "AspNetConnection": "Data Source=SVR2016SQL2017;Initial Catalog=PhBkAspNet;Persist Security Info=True;User ID=sa;Password=your_password_here"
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
    options.UseSqlServer(configuration.GetConnectionString("AspNetConnection")));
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