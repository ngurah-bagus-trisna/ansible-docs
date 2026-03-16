> MODULE [1mcommunity.general.kibana_plugin[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/kibana_plugin.py)

  This module can be used to manage Kibana plugins.

[1mOPTIONS[0m (red indicates it is required):

   allow_root  Whether to allow `kibana' and `kibana-plugin' to be run
               as root. Passes the `--allow-root' flag to these
               commands.
        default: false
        type: bool

   force   Delete and re-install the plugin. Can be useful for plugins
           update.
        default: false
        type: bool

   [1mname[0m    Name of the plugin to install.
        type: str

   plugin_bin  Location of the Kibana binary.
        default: /opt/kibana/bin/kibana
        type: path

   plugin_dir  Your configured plugin directory specified in Kibana.
        default: /opt/kibana/installedPlugins/
        type: path

   state   Desired state of a plugin.
        choices: [present, absent]
        default: present
        type: str

   timeout  Timeout setting: `30s', `1m', `1h' and so on.
        default: 1m
        type: str

   url     Set exact URL to download the plugin from.
           For local file, prefix its absolute path with `file://'.
        default: null
        type: str

   version  Version of the plugin to be installed.
            If plugin exists with previous version, plugin will
            [1mnot[0m be updated unless `force' is set to `true'.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Thierno IB. BARRY (@barryib)

[1mEXAMPLES:[0m
- name: Install Elasticsearch head plugin
  community.general.kibana_plugin:
    state: present
    name: elasticsearch/marvel

- name: Install specific version of a plugin
  community.general.kibana_plugin:
    state: present
    name: elasticsearch/marvel
    version: '2.3.3'

- name: Uninstall Elasticsearch head plugin
  community.general.kibana_plugin:
    state: absent
    name: elasticsearch/marvel

[1mRETURN VALUES:[0m

   cmd     The launched command during plugin management (install /
           remove).
        returned: success
        type: str

   name    The plugin name to install or remove.
        returned: success
        type: str

   state   The state for the managed plugin.
        returned: success
        type: str

   stderr  The command stderr.
        returned: success
        type: str

   stdout  The command stdout.
        returned: success
        type: str

   timeout  The timeout for plugin download.
        returned: success
        type: str

   url     The URL from where the plugin is installed from.
        returned: success
        type: str

