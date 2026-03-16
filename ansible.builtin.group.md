> MODULE [1mansible.builtin.group[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/group.py)

  Manage presence of groups on a host.
  For Windows targets, use the ansible.windows.win_group module
  instead.

[1mOPTIONS[0m (red indicates it is required):

   force   Whether to delete a group even if it is the primary group
           of a user.
           Only applicable on platforms which implement a `--force'
           flag on the group deletion command.
        default: false
        type: bool

   gid     Optional [4mGID[0m to set for the group.
        default: null
        type: int

   gid_max  Sets the GID_MAX value for group creation.
            Overwrites /etc/login.defs default value.
            Currently supported on Linux. Does nothing when used with
            other platforms.
            Requires `local' is omitted or `False'.
        default: null
        type: int

   gid_min  Sets the GID_MIN value for group creation.
            Overwrites /etc/login.defs default value.
            Currently supported on Linux. Does nothing when used with
            other platforms.
            Requires `local' is omitted or `False'.
        default: null
        type: int

   local   Forces the use of "local" command alternatives on platforms
           that implement it.
           This is useful in environments that use centralized
           authentication when you want to manipulate the local
           groups. (for example, it uses `lgroupadd' instead of
           `groupadd').
           This requires that these commands exist on the targeted
           host, otherwise it will be a fatal error.
        default: false
        type: bool

   [1mname[0m    Name of the group to manage.
        type: str

   non_unique  This option allows to change the group ID to a
               non-unique value. Requires `gid'.
               Not supported on macOS or BusyBox distributions.
        default: false
        type: bool

   state   Whether the group should be present or not on the remote
           host.
        choices: [absent, present]
        default: present
        type: str

   system  If `yes', indicates that the group created is a system
           group.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mSEE ALSO:[0m
      * Module ansible.builtin.user
           The official documentation on the
           ansible.builtin.user module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/user_module.html
      * Module ansible.windows.win_group

[1mREQUIREMENTS:[0m  groupadd, groupdel, groupmod


[1mAUTHOR[0m: Stephen Fromm (@sfromm)

[1mEXAMPLES:[0m
- name: Ensure group "somegroup" exists
  ansible.builtin.group:
    name: somegroup
    state: present

- name: Ensure group "docker" exists with correct gid
  ansible.builtin.group:
    name: docker
    state: present
    gid: 1750

[1mRETURN VALUES:[0m

   gid     Group ID of the group.
        returned: When `state' is `present'
        sample: 1001
        type: int

   name    Group name.
        returned: always
        sample: users
        type: str

   state   Whether the group is present or not.
        returned: always
        sample: absent
        type: str

   system  Whether the group is a system group or not.
        returned: When `state' is `present'
        sample: false
        type: bool

