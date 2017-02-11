### Admin
All permissions are granted to this group.

### Developer
All admin permissions are granted to this group, *except*:
* access_deletefile
* delete_file
* delete_backup
* delete_all_backups
* delete_archive

Plugin permissions will be granted by default.

### Publisher
All admin permissions are granted to this group, *except*:
* access_theme
* access_theme-edit
* access_components
* access_sitemap
* access_archives
* access_support
* access_plugins
* access_backups
* access_deletefile
* access_menu-manager
* access_profile
* access_health-check
* access_support
* delete_backup
* delete_all_backups
* restore_backup  

Plugin permissions will be granted by default.

### Webmaster
All *publisher* permissions are granted to this group, *and also*:
* access_backups
* access_plugins
* access_backups
* delete_uploads
* delete_backup
* delete_all_backups
* delete_archive
* restore_backup

Plugin permissions will be granted by default.

### Guest
Only these permissions are granted to this group:
* access_profile  

Plugin permissions will be denied by default.