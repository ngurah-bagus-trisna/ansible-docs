> MODULE [1mcommunity.general.capabilities[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/capabilities.py)

  This module manipulates files privileges using the Linux
  capabilities(7) system.

[1mOPTIONS[0m (red indicates it is required):

   [1mcapability[0m  Desired capability to set (with operator and flags, if
               `state=present') or remove (if `state=absent').
        aliases: [cap]
        type: str

   [1mpath[0m    Specifies the path to the file to be managed.
        aliases: [key]
        type: str

   state   Whether the entry should be present or absent in the file's
           capabilities.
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
        support: none

[1mNOTES:[0m
      * The capabilities system will automatically transform
        operators and flags into the effective set, so for
        example, `cap_foo=ep' will probably become `cap_foo+ep'.
      * This module does not attempt to determine the final
        operator and flags to compare, so you will want to
        ensure that your capabilities argument matches the final
        capabilities.

[1mAUTHOR[0m: Nate Coraor (@natefoo)

[1mEXAMPLES:[0m
- name: Set cap_sys_chroot+ep on /foo
  community.general.capabilities:
    path: /foo
    capability: cap_sys_chroot+ep
    state: present

- name: Remove cap_net_bind_service from /bar
  community.general.capabilities:
    path: /bar
    capability: cap_net_bind_service
    state: absent

