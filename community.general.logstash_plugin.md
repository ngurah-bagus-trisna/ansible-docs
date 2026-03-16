> MODULE [1mcommunity.general.logstash_plugin[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/logstash_plugin.py)

  Manages Logstash plugins.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Install plugin with that name.
        type: str

   plugin_bin  Specify logstash-plugin to use for plugin management.
        default: /usr/share/logstash/bin/logstash-plugin
        type: path

   proxy_host  Proxy host to use during plugin installation.
        default: null
        type: str

   proxy_port  Proxy port to use during plugin installation.
        default: null
        type: str

   state   Apply plugin state.
        choices: [present, absent]
        default: present
        type: str

   version  Specify plugin Version of the plugin to install. If plugin
            exists with previous version, it will NOT be updated.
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

[1mAUTHOR[0m: Loic Blot (@nerzhul)

[1mEXAMPLES:[0m
- name: Install Logstash beats input plugin
  community.general.logstash_plugin:
    state: present
    name: logstash-input-beats

- name: Install specific version of a plugin
  community.general.logstash_plugin:
    state: present
    name: logstash-input-syslog
    version: '3.2.0'

- name: Uninstall Logstash plugin
  community.general.logstash_plugin:
    state: absent
    name: logstash-filter-multiline

- name: Install Logstash plugin with alternate heap size
  community.general.logstash_plugin:
    state: present
    name: logstash-input-beats
  environment:
    LS_JAVA_OPTS: "-Xms256m -Xmx256m"

