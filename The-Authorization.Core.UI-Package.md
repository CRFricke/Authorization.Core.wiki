The UI package provides a GUI to manage your Users and Roles. It exposes the `AuthUiRole` 
class which extends the Core package's `AuthRole` class and adds a Description property. The UI package 
also exposes the `AuthUiUser` class which extends `AuthUser` and  adds the `GivenName` and `Surname` 
properties. And finally, the UI package exposes the `AuthUiContext` and `AuthUiContext<TUser, TRole>` 
classes that derive from `AuthDbContext` and `AuthDbContext<TUser, TRole>` respectively.

The following steps can be used to install and configure the package.

1. [Installing the Authorization.Core.UI package](docs/Install-UI-Package.md)
2. [Configure your Roles and Users](docs/Configure-UI-Roles-and-Users.md)
3. [Testing and Enforcing Authorization](docs/Enforcing-Authorization.md)

The following sections describe the UI package's management pages.

- [Role Management Pages](docs/UI-Role-Management-Page.md)
- [User Management Pages](docs/UI-User-Management-Page.md)