This plugin allows prints your build time RPM macros (via `rpm --showrc`), which may help identify problems or reproduced the build.

It prints information about all defined RPM macros.

## Configuration

You can enable the plugin using this settings:

    config_opts['plugin_conf']['showrc_enable'] = True
    config_opts['plugin_conf']['showrc_opts'] = {}

Available since version XXXXXX

This plugin is DISABLED by default.
