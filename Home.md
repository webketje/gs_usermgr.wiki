GS UserMgr is an attempt at a more flexible and modern user management system to replace the severely outdated GetSimple CMS [MultiUser plugin](http://get-simple.info/extend/plugin/multi-user/133/). Requires PHP 5.3+ and has following features:

* 30 [[standard permissions|Standard-permissions]], 5 [[standard user groups|Standard-usergroups]] (admin, developer, webmaster, publisher, guest).
* A customizable [[unauthorized.php admin page|Unauthorized-page]].
* [[PHP functions|PHP:-API]] to create users, register user groups, permissions.
* PHP [[hooks and filters|PHP:-Hooks-and-filters]] (page-access, permissions-hook, permissions-css, permissions-js)

## Installation
Download the plugin from the GS Extend repository (or directly from Github).  
Unzip the plugin to the `plugins` directory of your GS installation.

## Quick test

Add the node `<GROUP>publisher</GROUP>` to your user XML file in `/data/users/`, and reload the admin dashboard. You should see the difference.

## How it works

There are users, permissions, and user groups.  
_Users_ belong to a _user group_. A _user group_ is just a collection of zero to all _permissions_, whose members are all users assigned to that group. 

### Permissions
__Permissions__ can be page access (PHP) or sidebar/ page section/ button etc. access (CSS/ Javascript). Even if a user somehow manages to find a link to an unauthorized page, page access restrictions will redirect them to an "Unauthorized" page. Permissions can be _granted_ or _denied_ to _user groups_. Access to `logout.php`, `index.php` (login), `load.php` (plugin base), and `unauthorized.php` files can not be restricted.  
[[Read more about working with permissions|How-to:-Plugin-permissions]].  
[[View the list of standard permissions|standard-permissions]].

### User groups
__User groups__ are _granted_ no permissions by default, except for the `admin` group, which has all permissions at all times. User groups can _extend_ other user groups: they will then inherit all permissions from the extended user group. They can also be _granted_ or _denied_ additional permissions.  
[[Read more about working with user groups|How-to:-User-groups]].   
[[View the list of standard user groups|standard-usergroups]].

### Users
__Users__ are all admin by default. In order to assign a user to a user group with limited permissions, the `user.xml` file must contain a node `<GROUP>group_name</GROUP>`, and the `group_name.xml` file must exist in `/data/user_groups/`. You can find the `user.xml` files in the `/data/users/` directory. Users can be manipulated in PHP easily.  
[[Read more about working with users|users]].  