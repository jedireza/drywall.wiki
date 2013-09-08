This goal of this page is to explain the connection between users and their roles. To best understand what these concepts see these schema files from the project:

 - `/schema/User.js`
 - `/schema/Account.js`
 - `/schema/Admin.js`

### Users

The User schema was designed to facilitate the login system no matter what role is being played. After a user is authenticated you have access to the roles that user can play. User instances have the following methods:

 - `User#canPlayRoleOf` - out of the box, you'll find this method used in the `/routes.js` file to limit access to specific areas of the site.
 - `User#defaultReturnUrl` - though not often, users can play multiple roles. This method helps us determine a good place to send users when we don't know where else to send them (ex: after login with no returnUrl supplied).

The User schema has a field `isActive` which the login screen uses to validate credentials. It can be used as a simple way to prevent a user from logging in. It's not recommended to make it represent anything more than that.

### Roles (Accounts, Admins & _______)
