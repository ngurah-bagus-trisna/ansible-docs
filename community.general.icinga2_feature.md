> MODULE [1mcommunity.general.icinga2_feature[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/icinga2_feature.py)

  This module can be used to enable or disable an Icinga2 feature.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    This is the feature name to enable or disable.
        type: str

   state   If set to `present' and feature is disabled, then feature
           is enabled.
           If set to `present' and feature is already enabled, then
           nothing is changed.
           If set to `absent' and feature is enabled, then feature is
           disabled.
           If set to `absent' and feature is already disabled, then
           nothing is changed.
        choices: [present, absent]
        default: present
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
- name: Enable ido-pgsql feature
  community.general.icinga2_feature:
    name: ido-pgsql
    state: present

- name: Disable api feature
  community.general.icinga2_feature:
    name: api
    state: absent

