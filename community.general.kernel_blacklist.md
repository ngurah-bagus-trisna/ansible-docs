> MODULE [1mcommunity.general.kernel_blacklist[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/kernel_blacklist.py)

  Add or remove kernel modules from blacklist.

[1mOPTIONS[0m (red indicates it is required):

   blacklist_file  If specified, use this blacklist file instead of
                   `/etc/modprobe.d/blacklist-ansible.conf'.
        default: /etc/modprobe.d/blacklist-ansible.conf
        type: str

   [1mname[0m    Name of kernel module to black- or whitelist.
        type: str

   state   Whether the module should be present in the blacklist or
           absent.
        choices: [absent, present]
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
        support: full

[1mAUTHOR[0m: Matthias Vogelgesang (@matze)

[1mEXAMPLES:[0m
- name: Blacklist the nouveau driver module
  community.general.kernel_blacklist:
    name: nouveau
    state: present

