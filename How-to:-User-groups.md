## Easily adding user groups

User group XML files are stored in `plugins/usermgr/groups`. The easiest way to create one, is simply copying an existing file, and giving it another filename and `<name>` node value.
The following is an example of a user group file:

````
<?xml version="1.0" encoding="UTF-8"?>
<item>
  <name>publisher</name>
  <extend>admin</extend>
  <deny>
    <permission>access_theme</permission>
    <permission>access_theme-edit</permission>
    <permission>access_components</permission>
    <permission>access_sitemap</permission>
    <permission>access_archives</permission>
    <permission>access_support</permission>
    <permission>access_plugins</permission>
    <permission>access_backups</permission>
    <permission>access_deletefile</permission>
    <permission>access_menu-manager</permission>
    <permission>access_settings</permission>
    <permission>access_health-check</permission>
    <permission>access_support</permission>
    <permission>delete_backup</permission>
    <permission>delete_all_backups</permission>
    <permission>restore_backup</permission>
  </deny>
</item>
````
The `<name>` node is the ID of the group used in PHP.  
The `<extend>` node (optional) is the ID of the group on which this group is based. That means the group will get the same permissions as the `<extend>` group. Groups with the `admin` group as base are certain to have newly added permissions granted by default.  
_Note: because the admin role has all permissions granted, granting it new permissions will have no effect._  
The `<deny>` node (optional) indicates permissions that should be *denied* for this group.  
The `<grant>` node (optional) indicates permissions that should be *granted* for this group.



## PHP API

New user groups can _be registered_, if they haven't been registered previously. For example, you could create a group that is not allowed to delete anything: pages, files, archives, etc.

````
$usrmgr = usermgr();

$nodelete_group_definition = array(
  'name'   => 'nodelete',
  'extend' => 'admin',
  'deny'   =>  array('access_deletefile', 'delete_archive')
);

$nodelete_group = UserGroup::create('custom_group');
$usrmgr->register('groups', $nodelete_group);
// or $usrmgr->groups->register($nodelete_group);
````
Existing user groups can be _granted_ or _denied_ additional permissions:

````
$usrmgr = usermgr();
$publisher = $usrmgr->get('groups', 'publisher');

$publisher->grant('access_deletefile', 'access_theme');
$publisher->deny('access_files');
````

User groups can _extend_ existing user groups, inheriting all the granted and denied permissions. 

````
$usermgr = usermgr();
$group = $usermgr->get('groups', 'publisher');
$admin_group = $usrmgr->get('groups', 'admin');
$group->extend('admin');
$manager->extend('editor', array('additional_perm1', 'additional_perm2'));
````

All permissions granted to a user group can be consulted:

````
$usermgr = usermgr();
$publisher = $usermgr->get('groups', 'publisher');
debugLog($publisher->permissions());
````