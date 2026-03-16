> MODULE [1mcommunity.general.git_config_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/git_config_info.py)

  The community.general.git_config_info module reads the git
  configuration by invoking `git config'.

[1mOPTIONS[0m (red indicates it is required):

   name    The name of the setting to read.
           If not provided, all settings will be returned as
           `config_values'.
        default: null
        type: str

   path    Path to a git repository or file for reading values from a
           specific repo.
           If `scope' is `local', this must point to a repository to
           read from.
           If `scope' is `file', this must point to specific git
           config file to read from.
           Otherwise `path' is ignored if set.
        default: null
        type: path

   scope   Specify which scope to read values from.
           If set to `global', the global git config is used. `path'
           is ignored.
           If set to `system', the system git config is used. `path'
           is ignored.
           If set to `local', `path' must be set to the repo to read
           from.
           If set to `file', `path' must be set to the config file to
           read from.
        choices: [global, system, local, file]
        default: system
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mREQUIREMENTS:[0m  git


[1mAUTHOR[0m: Guenther Grill (@guenhter)

[1mEXAMPLES:[0m
- name: Read a system wide config
  community.general.git_config_info:
    name: core.editor
  register: result

- name: Show value of core.editor
  ansible.builtin.debug:
    msg: "{{ result.config_value | default('(not set)', true) }}"

- name: Read a global config from ~/.gitconfig
  community.general.git_config_info:
    name: alias.remotev
    scope: global

- name: Read a project specific config
  community.general.git_config_info:
    name: color.ui
    scope: local
    path: /etc

- name: Read all global values
  community.general.git_config_info:
    scope: global

- name: Read all system wide values
  community.general.git_config_info:

- name: Read all values of a specific file
  community.general.git_config_info:
    scope: file
    path: /etc/gitconfig

[1mRETURN VALUES:[0m

   config_value  When `name' is set, a string containing the value of
                 the setting in name. If `name' is not set, empty. If
                 a config key such as `push.pushoption' has more then
                 one entry, just the first one is returned here.
        returned: success if `name' is set
        sample: vim
        type: str

   config_values  This is a dictionary mapping a git configuration
                  setting to a list of its values.
                  When `name' is not set, all configuration settings
                  are returned here.
                  When `name' is set, only the setting specified in
                  `name' is returned here. If that setting is not set,
                  the key will still be present, and its value will be
                  an empty list.
        returned: success
        sample:
          alias.remotev:
          - remote -v
          color.ui:
          - auto
          core.editor:
          - vim
          push.pushoption:
          - merge_request.create
          - merge_request.draft
        type: dict

