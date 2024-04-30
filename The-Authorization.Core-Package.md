The Core package uses `Claims` to represent the access rights defined by the application. These Claims are 
assigned to Roles using the ASP.NET Core Identity Framework's `IdentityRoleClaim` class. Roles are assigned 
to Users via the Identity Framework's `IdentityUserClaim` class.

The package exposes the `AuthUser` and `AuthRole` classes which extend the Identity Framework's `IdentityUser` 
and `IdentityRole` classes. 

The Core package also exposes the `AuthDbContext` and a generic `AuthDbContext<TUser, TRole>` class. 
These classes extend the Identity Framework's `IdentityDbContext<TUser, TRole, string>` class. They 
provide a virtual `SeedDatabase` method which is used to ensure that the Administrator Role and User 
account exist in the database during application startup. The method can be overriden in a derived class to 
provide similar functionality for your application.

If you will be installing the Authorization.Core.UI package, you can skip ahead to that section. 
Otherwise, you can use the following steps to install and configure the Core package.

1. [Install the Authorization.Core package](docs/Install-Core-Package.md)
2. [Configure your Roles and Users](docs/Configure-Core-Roles-and-Users.md)
3. [Testing and Enforcing Authorization](docs/Enforcing-Authorization.md)
