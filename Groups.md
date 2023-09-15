# Groups

## How groups works

The plugin features a grouping system for plugins. Users can create, modify, and view groups using specific commands. When all the plugins within a defined group are deactivated, and the PluginControl is activated, a [specified action](https://github.com/SrBedrock/PluginControl/wiki/Configuration#actions) will be triggered. However, if at least one plugin within that group remains active, no action will be taken.

**Here's a command guide**:

- `/pc group create <group-name>`: Creates a new group.
- `/pc group delete <group-name>`: Deletes a specified group.
- `/pc group add <group-name> <plugin-name>`: Adds a plugin to a specified group.
- `/pc group remove <group-name> <plugin-name>`: Removes a plugin from a specified group.
- `/pc group list`: Lists all groups.
- `/pc group list <group-name>`: Lists all plugins within a specified group.

**Example**:

- `/plugincontrol group create signs`
- `/plugincontrol group add signs CommandSigns`
- `/plugincontrol group add signs ServerSigns`

If either the `CommandSigns` or `ServerSigns` plugin is active, no action will be taken. However, if both plugins are deactivated, the action defined in the configuration will be executed.

I hope this explanation provides clarity on the grouping system of your plugin!