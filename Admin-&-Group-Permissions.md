The goal of this page is to explain how to explain how the `Admin` and `AdminGroup` permission features were created and how you can use them to restrict access to entire areas of your website and/or certain functionality of a page or resource. To best understand these concepts see these schema files from the project:

 - `/schema/Admin.js`
 - `/schema/AdminGroup.js`

### Group Memberships

Administrators can be members of zero or many Admin Groups. You can change an Administrator's group memberships by going to their details page `/admin/administrators/:id/`.

### Permitting Based on Membership

The method `isMemberOf(groupId)` is available to you during request logic. You can use this to check if a member is a member of a group like so:

```js
if (req.user.roles.admin.isMemberOf('root')) {
  //yes, is a member of 'root'
}
```

You can see us using this out of the box in `/views/admin/users/index.js` to validate if a user can link Users documents to Admin documents.

```js
workflow.on('validate', function() {
  if (!req.user.roles.admin.isMemberOf('root')) {
    workflow.outcome.errors.push('You may not link users to admins.');
    return workflow.emit('response');
  }
  ...
```

### Permissions

Both the `Admin` and the `AdminGroup` schemas have a field called `permissions`. These fields are both define like so:

```js
...
permissions: [{ name: String, permit: Boolean }],
...
```

As you can see, these are just simple lists of permission names and true/false values representing if that Admin or AdminGroup is permitted to use that permission.



### \*WIP\* - this page is under construction

### Use the Force

I hope this was helpful. If you have questions or think this page should be expanded please contribute by opening an issue or updating this page.