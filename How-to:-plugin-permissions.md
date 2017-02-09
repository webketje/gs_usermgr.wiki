You can easily define your own permissions and rules through [[GS UsrMgr's hooks & filters|PHP:-Hooks-&-filters]]. If your plugin page replaces an existing page (e.g. I18n_base replaces `pages.php` with `load.php?id=i18n_base`), you can apply existing permission checks to your plugin page (e.g. for i18n_base, `access_pages`), else you can define new permissions (e.g. `access_plugin_i18n_base`).

You can do this either in your plugin files (if you are the plugin owner), or in a file **with the same name as your main plugin file** in the directory `/plugins/usermgr/groups/` (if you are not the plugin owner, or if you prefer).

This is how you register a basic plugin page permission:
````
function myplugin_permissions() {
  $usrmgr = usermgr();
  $usrmgr->register('permissions', 'access_plugin_myplugin');
}
add_action('permissions-hook', 'myplugin_permissions');
````


