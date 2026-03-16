> MODULE [1mcommunity.general.dnf_config_manager[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/dnf_config_manager.py)

  This module enables or disables repositories using the `dnf
  config-manager' sub-command.

[1mOPTIONS[0m (red indicates it is required):

   name    Repository ID, for example `crb'.
        default: []
        elements: str
        type: list

   state   Whether the repositories should be `enabled' or `disabled'.
        choices: [enabled, disabled]
        default: enabled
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

[1mSEE ALSO:[0m
      * Module ansible.builtin.dnf
           The official documentation on the ansible.builtin.dnf
           module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/dnf_module.html
      * Module ansible.builtin.yum_repository
           The official documentation on the
           ansible.builtin.yum_repository module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/yum_repository_module.html

[1mREQUIREMENTS:[0m  dnf, dnf-plugins-core


[1mAUTHOR[0m: Andrew Hyatt (@ahyattdev) <andy@hyatt.xyz>

[1mEXAMPLES:[0m
- name: Ensure the crb repository is enabled
  community.general.dnf_config_manager:
    name: crb
    state: enabled

- name: Ensure the appstream and zfs repositories are disabled
  community.general.dnf_config_manager:
    name:
      - appstream
      - zfs
    state: disabled

[1mRETURN VALUES:[0m

   changed_repos  Repositories changed.
        elements: str
        returned: success
        sample: [crb]
        type: list

   repo_states_post  Repository states after action taken.
        returned: success
        sample:
          disabled:
          - appstream-debuginfo
          - appstream-source
          - baseos-debuginfo
          - baseos-source
          - crb-debug
          - crb-source
          enabled:
          - appstream
          - baseos
          - crb
        type: dict
        contains:

           disabled  Disabled repository IDs.
          elements: str
          returned: success
          type: list

           enabled  Enabled repository IDs.
          elements: str
          returned: success
          type: list

   repo_states_pre  Repo IDs before action taken.
        returned: success
        sample:
          disabled:
          - appstream-debuginfo
          - appstream-source
          - baseos-debuginfo
          - baseos-source
          - crb-debug
          - crb-source
          enabled:
          - appstream
          - baseos
          - crb
        type: dict
        contains:

           disabled  Disabled repository IDs.
          elements: str
          returned: success
          type: list

           enabled  Enabled repository IDs.
          elements: str
          returned: success
          type: list

