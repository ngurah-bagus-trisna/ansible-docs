> MODULE [1mcommunity.general.ip_netns[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ip_netns.py)

  Create or delete network namespaces using the `ip' command.

[1mOPTIONS[0m (red indicates it is required):

   name    Name of the namespace.
        default: null
        type: str

   state   Whether the namespace should exist.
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

[1mREQUIREMENTS:[0m  ip


[1mAUTHOR[0m: Arie Bregman (@bregman-arie)

[1mEXAMPLES:[0m
- name: Create a namespace named mario
  community.general.ip_netns:
    name: mario
    state: present

- name: Delete a namespace named luigi
  community.general.ip_netns:
    name: luigi
    state: absent

