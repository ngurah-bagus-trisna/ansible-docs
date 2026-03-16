> MODULE [1mcommunity.general.git_config[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/git_config.py)

  The community.general.git_config module changes git configuration by
  invoking `git config'. This is needed if you do not want to use
  ansible.builtin.template for the entire git config file (for example
  because you need to change just `user.email' in `/etc/.git/config').
  Solutions involving ansible.builtin.command are cumbersome or do not
  work correctly in check mode.

[1mOPTIONS[0m (red indicates it is required):

   add_mode  Specify if a value should replace the existing value(s)
             or if the new value should be added alongside other
             values with the same name.
             This option is only relevant when adding/replacing
             values. If `state=absent' or values are just read out,
             this option is not considered.
        choices: [add, replace-all]
        default: replace-all
        type: str

   file    Path to an adhoc git configuration file to be managed using
           the `file' scope.
        default: null
        type: path

   list_all  List all settings (optionally limited to a given
             `scope').
             This option is [1mdeprecated[0m and will be removed
             from community.general 11.0.0. Please use
             community.general.git_config_info instead.
        default: false
        type: bool

   name    The name of the setting. If no value is supplied, the value
           will be read from the config if it has been set.
        default: null
        type: str

   repo    Path to a git repository for reading and writing values
           from a specific repo.
        default: null
        type: path

   scope   Specify which scope to read/set values from.
           This is required when setting config values.
           If this is set to `local', you must also specify the `repo'
           parameter.
           If this is set to `file', you must also specify the `file'
           parameter.
           It defaults to system only when not using `list_all=true'.
        choices: [file, local, global, system]
        default: null
        type: str

   state   Indicates the setting should be set/unset. This parameter
           has higher precedence than `value' parameter: when
           `state=absent' and `value' is defined, `value' is
           discarded.
        choices: [present, absent]
        default: present
        type: str

   value   When specifying the name of a single setting, supply a
           value to set that setting to the given value.
           From community.general 11.0.0 on, `value' will be required
           if `state=present'. To read values, use the
           community.general.git_config_info module instead.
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

[1mREQUIREMENTS:[0m  git


[1mAUTHOR[0m: Matthew Gamble (@djmattyg007), Marius Gedminas (@mgedmin)

[1mEXAMPLES:[0m
- name: Add a setting to ~/.gitconfig
  community.general.git_config:
    name: alias.ci
    scope: global
    value: commit

- name: Add a setting to ~/.gitconfig
  community.general.git_config:
    name: alias.st
    scope: global
    value: status

- name: Remove a setting from ~/.gitconfig
  community.general.git_config:
    name: alias.ci
    scope: global
    state: absent

- name: Add a setting to ~/.gitconfig
  community.general.git_config:
    name: core.editor
    scope: global
    value: vim

- name: Add a setting system-wide
  community.general.git_config:
    name: alias.remotev
    scope: system
    value: remote -v

- name: Add a setting to a system scope (default)
  community.general.git_config:
    name: alias.diffc
    value: diff --cached

- name: Add a setting to a system scope (default)
  community.general.git_config:
    name: color.ui
    value: auto

- name: Add several options for the same name
  community.general.git_config:
    name: push.pushoption
    value: "{{ item }}"
    add_mode: add
  loop:
    - merge_request.create
    - merge_request.draft

- name: Make etckeeper not complaining when it is invoked by cron
  community.general.git_config:
    name: user.email
    repo: /etc
    scope: local
    value: 'root@{{ ansible_fqdn }}'

[1mRETURN VALUES:[0m

   config_value  When `list_all=false' and value is not set, a string
                 containing the value of the setting in name.
        returned: success
        sample: vim
        type: str

   config_values  When `list_all=true', a dict containing key/value
                  pairs of multiple configuration settings.
        returned: success
        sample:
          alias.diffc: diff --cached
          alias.remotev: remote -v
          color.ui: auto
          core.editor: vim
        type: dict

