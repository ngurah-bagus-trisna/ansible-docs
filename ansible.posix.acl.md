> MODULE [1mansible.posix.acl[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/acl.py)

  Set and retrieve file ACL information.

[1mOPTIONS[0m (red indicates it is required):

   default  If the target is a directory, setting this to `true' will
            make it the default ACL for entities created inside the
            directory.
            Setting `default' to `true' causes an error if the path is
            a file.
        default: false
        type: bool

   entity  The actual user or group that the ACL applies to when
           matching entity types user or group are selected.
        default: ''
        type: str

   entry   DEPRECATED.
           The ACL to set or remove.
           This must always be quoted in the form of
           `<etype>:<qualifier>:<perms>'.
           The qualifier may be empty for some types, but the type and
           perms are always required.
           `-' can be used as placeholder when you do not care about
           permissions.
           This is now superseded by entity, type and permissions
           fields.
        default: null
        type: str

   etype   The entity type of the ACL to apply, see `setfacl'
           documentation for more info.
        choices: [group, mask, other, user]
        default: null
        type: str

   follow  Whether to follow symlinks on the path if a symlink is
           encountered.
        default: true
        type: bool

   [1mpath[0m    The full path of the file or object.
        aliases: [name]
        type: path

   permissions  The permissions to apply/remove can be any combination
                of `r', `w', `x'
                (read, write and execute respectively), and `X'
                (execute permission if the file is a directory or
                already has execute permission for some user)
        default: null
        type: str

   recalculate_mask  Select if and when to recalculate the effective
                     right masks of the files.
                     See `setfacl' documentation for more info.
                     Incompatible with `state=query'.
        choices: [default, mask, no_mask]
        default: default
        type: str

   recursive  Recursively sets the specified ACL.
              Incompatible with `state=query'.
              Alias `recurse' added in version 1.3.0.
        aliases: [recurse]
        default: false
        type: bool

   state   Define whether the ACL should be present or not.
           The `query' state gets the current ACL without changing it,
           for use in `register' operations.
        choices: [absent, present, query]
        default: query
        type: str

   use_nfsv4_acls  Use NFSv4 ACLs instead of POSIX ACLs.
        default: false
        type: bool

[1mNOTES:[0m
      * The `acl' module requires that ACLs are enabled on the
        target filesystem and that the `setfacl' and `getfacl'
        binaries are installed.
      * As of Ansible 2.0, this module only supports Linux
        distributions.
      * As of Ansible 2.3, the [4mname[0m option has been
        changed to [4mpath[0m as default, but [4mname[0m
        still works as well.

[1mAUTHOR[0m: Brian Coca (@bcoca), Jérémie Astori (@astorije)

[1mEXAMPLES:[0m
- name: Grant user Joe read access to a file
  ansible.posix.acl:
    path: /etc/foo.conf
    entity: joe
    etype: user
    permissions: r
    state: present

- name: Removes the ACL for Joe on a specific file
  ansible.posix.acl:
    path: /etc/foo.conf
    entity: joe
    etype: user
    state: absent

- name: Sets default ACL for joe on /etc/foo.d/
  ansible.posix.acl:
    path: /etc/foo.d/
    entity: joe
    etype: user
    permissions: rw
    default: true
    state: present

- name: Same as previous but using entry shorthand
  ansible.posix.acl:
    path: /etc/foo.d/
    entry: default:user:joe:rw-
    state: present

- name: Obtain the ACL for a specific file
  ansible.posix.acl:
    path: /etc/foo.conf
  register: acl_info

[1mRETURN VALUES:[0m

   acl     Current ACL on provided path (after changes, if any)
        returned: success
        sample: ['user::rwx', 'group::rwx', 'other::rwx']
        type: list

