The User Management page is the landing page for all User management functions.

The default Area for the page is `Authorization`, however it can be changed by specifying a different 
value for the `options.FriendlyAreaName` property of the `AddAuthorizationCoreUI` clause 
as described in [Update Startup.cs](Install-UI-Package.md#update-startupcs-programcs-in-net-60).

Our sample web application specifies "Admin" for FriendlyAreaName. As a result, the application's User 
Management page is located at `https://localhost:7214/Admin/User` (as seen in the screen capture 
below).

The following links are available on this page:

|**Link**|**Action**|
|:---:|---|
|Create New| Displays the [Create User](Create-User-Page) page which is used to configure a new User.|
|![Edit](images/pencil-square.svg)|Displays the [Edit User](Edit-User-Page) page which is used to edit the associated User.|
|![View](images/binoculars.svg)|Displays the [User Details](User-Details-Page) page which is used to view the details of the associated User.|
|![Delete](images/trash.svg)|Displays the [Delete User](Delete-User-Page) page which can be used to delete the associated User.|

&nbsp;
![User Management Page](images/UserManagement.png)

