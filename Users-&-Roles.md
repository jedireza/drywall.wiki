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

There are certainly some ideas/projects that could be wildly successful and never use the Admin role in Drywall. You're not required to make use of it. However, once a system has users, we usually need a way to manage and support them.

There are some important differences between what Account and Admin roles were designed for. Think of Accounts as the "customer" of a system and think of Admins as the "owners" or "moderators". Take a support ticket feature for example. Accounts would be the users that created support tickets, while Admins would be the users who could see all tickets, reply to them, be assigned to them and see aggregate reports about them.

__Why are roles separate from Users?__ For sanity really. Did you realize that both Admins and Accounts are indeed Users? Both of them need to login, both of them can forget their passwords and have them reset. Storing this information on both the Account and Admin schemas would complicate the login logic, which could push us to create two separate login screens or overly abstract it.