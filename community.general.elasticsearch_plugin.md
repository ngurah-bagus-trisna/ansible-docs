> MODULE [1mcommunity.general.elasticsearch_plugin[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/elasticsearch_plugin.py)

  Manages Elasticsearch plugins.

[1mOPTIONS[0m (red indicates it is required):

   force   Force batch mode when installing plugins. This is only
           necessary if a plugin requires additional permissions and
           console detection fails.
        default: false
        type: bool

   [1mname[0m    Name of the plugin to install.
        type: str

   plugin_bin  Location of the plugin binary. If this file is not
               found, the default plugin binaries will be used.
        default: null
        type: path

   plugin_dir  Your configured plugin directory specified in
               Elasticsearch.
        default: /usr/share/elasticsearch/plugins/
        type: path

   proxy_host  Proxy host to use during plugin installation.
        default: null
        type: str

   proxy_port  Proxy port to use during plugin installation.
        default: null
        type: str

   src     Optionally set the source location to retrieve the plugin
           from. This can be a `file://' URL to install from a local
           file, or a remote URL. If this is not set, the plugin
           location is just based on the name.
           The name parameter must match the descriptor in the plugin
           ZIP specified.
           Is only used if the state would change, which is solely
           checked based on the name parameter. If, for example, the
           plugin is already installed, changing this has no effect.
           For ES 1.x use `url'.
        default: null
        type: str

   state   Desired state of a plugin.
        choices: [present, absent]
        default: present
        type: str

   timeout  Timeout setting: `30s', `1m', `1h'...
            Only valid for Elasticsearch < 5.0. This option is ignored
            for Elasticsearch > 5.0.
        default: 1m
        type: str

   url     Set exact URL to download the plugin from (Only works for
           ES 1.x).
           For ES 2.x and higher, use src.
        default: null
        type: str

   version  Version of the plugin to be installed. If plugin exists
            with previous version, it will NOT be updated.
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

[1mAUTHOR[0m: Mathew Davies (@ThePixelDeveloper), Sam Doran (@samdoran)

[1mEXAMPLES:[0m
- name: Install Elasticsearch Head plugin in Elasticsearch 2.x
  community.general.elasticsearch_plugin:
    name: mobz/elasticsearch-head
    state: present

- name: Install a specific version of Elasticsearch Head in Elasticsearch 2.x
  community.general.elasticsearch_plugin:
    name: mobz/elasticsearch-head
    version: 2.0.0

- name: Uninstall Elasticsearch head plugin in Elasticsearch 2.x
  community.general.elasticsearch_plugin:
    name: mobz/elasticsearch-head
    state: absent

- name: Install a specific plugin in Elasticsearch >= 5.0
  community.general.elasticsearch_plugin:
    name: analysis-icu
    state: present

- name: Install the ingest-geoip plugin with a forced installation
  community.general.elasticsearch_plugin:
    name: ingest-geoip
    state: present
    force: true

