> MODULE [1mcommunity.general.zfs_delegate_admin[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/zfs_delegate_admin.py)

  Manages ZFS file system delegated administration permissions, which
  allow unprivileged users to perform ZFS operations normally
  restricted to the superuser.
  See the `zfs allow' section of `zfs(1M)' for detailed explanations
  of options.
  This module attempts to adhere to the behavior of the command line
  tool as much as possible.

[1mOPTIONS[0m (red indicates it is required):

   descendents  Apply permissions to `name''s descendents (`zfs allow
                -d').
        default: null
        type: bool

   everyone  Apply permissions to everyone.
        default: false
        type: bool

   groups  List of groups to whom permission(s) should be granted.
        default: null
        elements: str
        type: list

   local   Apply permissions to `name' locally (`zfs allow -l').
        default: null
        type: bool

   [1mname[0m    File system or volume name, for example `rpool/myfs'.
        type: str

   permissions  The list of permission(s) to delegate (required if
                `state=present').
                Supported permissions depend on the ZFS version in
                use. See for example
                https://openzfs.github.io/openzfs-docs/man/8/zfs-allow.8.html
                for OpenZFS.
        default: null
        elements: str
        type: list

   recursive  Unallow permissions recursively (ignored when
              `state=present').
        default: false
        type: bool

   state   Whether to allow (`present'), or unallow (`absent') a
           permission.
           When set to `present', at least one "entity" param of
           `users', `groups', or `everyone' are required.
           When set to `absent', removes permissions from the
           specified entities, or removes all permissions if no entity
           params are specified.
        choices: [absent, present]
        default: present
        type: str

   users   List of users to whom permission(s) should be granted.
        default: null
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  A ZFS/OpenZFS implementation that supports
        delegation with `zfs allow', including:
        Solaris >= 10, illumos (all versions), FreeBSD
        >= 8.0R, ZFS on Linux >= 0.7.0.


[1mAUTHOR[0m: Nate Coraor (@natefoo)

[1mEXAMPLES:[0m
- name: Grant `zfs allow` and `unallow` permission to the `adm` user with the default local+descendents scope
  community.general.zfs_delegate_admin:
    name: rpool/myfs
    users: adm
    permissions: allow,unallow

- name: Grant `zfs send` to everyone, plus the group `backup`
  community.general.zfs_delegate_admin:
    name: rpool/myvol
    groups: backup
    everyone: true
    permissions: send

- name: Grant `zfs send,receive` to users `foo` and `bar` with local scope only
  community.general.zfs_delegate_admin:
    name: rpool/myfs
    users: foo,bar
    permissions: send,receive
    local: true

- name: Revoke all permissions from everyone (permissions specifically assigned to users and groups remain)
  community.general.zfs_delegate_admin:
    name: rpool/myfs
    everyone: true
    state: absent

