The UI package provides a GUI to manage your Users and Roles. It exposes the `AuthUiRole` 
class which extends the Core package's `AuthRole` class and adds a Description property. The UI package 
also exposes the `AuthUiUser` class which extends `AuthUser` and  adds the `GivenName` and `Surname` 
properties. And finally, the UI package exposes the `AuthUiContext` and `AuthUiContext<TUser, TRole>` 
classes that derive from `AuthDbContext` and `AuthDbContext<TUser, TRole>` respectively.

The following steps can be used to install and configure the package.

1. [Installing the Authorization.Core.UI package](Installing-the-Authorization.Core.UI-package)
2. [Configure your Roles and Users](Configure-UI-Roles-and-Users)
3. [Enforcing Authorization](Enforcing-Authorization)

The following sections describe the UI package's management pages.

* [The Role Management User Interface](Role-Management-User-Interface)
* [The User Management User Interface](User-Management-User-Interface)