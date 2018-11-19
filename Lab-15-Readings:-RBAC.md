# Role-Based Access Control

Readings
* https://www.csoonline.com/article/3060780/security/5-steps-to-simple-role-based-access-control.html
* https://support.rackspace.com/how-to/overview-role-based-access-control-rbac/
* https://en.wikipedia.org/wiki/Role-based_access_control
* https://www.youtube.com/watch?v=C4NP8Eon3cA

## Notes

There are three main rules for Roles-Based Access Control:
1. **Role Assignment**: Users must be assigned a role before they can exercise any privileges.
2. **Role Authorization**: The user can only take on roles for which he or she is authorized.
3. **Permission Authorization**: A user can only exercise a permission if that permission is granted to the user's active role.

Essentially the pattern is:

> User -> Role -> Rights

Authenticate, then Role Activation

The user is authenticated, then activated in a role with associated permissions.

## Benefits of RBAC

* Policy is associated to roles, not persons. So persons coming and going and changing roles has no effect on policy.

* Design principle: always execute with least privilege available. RBAC gives us the ability to control easily for least privilege.

* Roles can be designed in a hierarchy in which higher level roles subsume permissions of lower level roles.

* The assignment of access rights becomes systematic and repeatable.

* Auditing security rights is much easier.