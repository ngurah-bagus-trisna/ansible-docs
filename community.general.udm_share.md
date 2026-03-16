> MODULE [1mcommunity.general.udm_share[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/udm_share.py)

  This module allows to manage samba shares on a univention corporate
  server (UCS). It uses the Python API of the UCS to create a new
  object or edit it.

[1mOPTIONS[0m (red indicates it is required):

   directorymode  Permissions for the share's root directory.
        default: '00755'
        type: str

   group   Directory owner group of the share's root directory.
        default: '0'
        type: str

   host    Host FQDN (server which provides the share), for example
           `{{ ansible_fqdn }}'. Required if `state=present'.
        default: null
        type: str

   [1mname[0m    Name.
        type: str

   nfsCustomSettings  Option name in exports file.
        aliases: [nfs_custom_settings]
        default: []
        elements: str
        type: list

   nfs_hosts  Only allow access for this host, IP address or network.
        default: []
        elements: str
        type: list

   [1mou[0m      Organisational unit, inside the LDAP Base DN.
        type: str

   owner   Directory owner of the share's root directory.
        default: '0'
        type: str

   path    Directory on the providing server, for example `/home'.
           Required if `state=present'.
        default: null
        type: path

   root_squash  Modify user ID for root user (root squashing).
        default: true
        type: bool

   sambaBlockSize  Blocking size.
        aliases: [samba_block_size]
        default: null
        type: str

   sambaBlockingLocks  Blocking locks.
        aliases: [samba_blocking_locks]
        default: true
        type: bool

   sambaBrowseable  Show in Windows network environment.
        aliases: [samba_browsable]
        default: true
        type: bool

   sambaCreateMode  File mode.
        aliases: [samba_create_mode]
        default: '0744'
        type: str

   sambaCscPolicy  Client-side caching policy.
        aliases: [samba_csc_policy]
        default: manual
        type: str

   sambaCustomSettings  Option name in `smb.conf' and its value.
        aliases: [samba_custom_settings]
        default: []
        elements: dict
        type: list

   sambaDirectoryMode  Directory mode.
        aliases: [samba_directory_mode]
        default: '0755'
        type: str

   sambaDirectorySecurityMode  Directory security mode.
        aliases: [samba_directory_security_mode]
        default: '0777'
        type: str

   sambaDosFilemode  Users with write access may modify permissions.
        aliases: [samba_dos_filemode]
        default: false
        type: bool

   sambaFakeOplocks  Fake oplocks.
        aliases: [samba_fake_oplocks]
        default: false
        type: bool

   sambaForceCreateMode  Force file mode.
        aliases: [samba_force_create_mode]
        default: false
        type: bool

   sambaForceDirectoryMode  Force directory mode.
        aliases: [samba_force_directory_mode]
        default: false
        type: bool

   sambaForceDirectorySecurityMode  Force directory security mode.
        aliases: [samba_force_directory_security_mode]
        default: false
        type: bool

   sambaForceGroup  Force group.
        aliases: [samba_force_group]
        default: null
        type: str

   sambaForceSecurityMode  Force security mode.
        aliases: [samba_force_security_mode]
        default: false
        type: bool

   sambaForceUser  Force user.
        aliases: [samba_force_user]
        default: null
        type: str

   sambaHideFiles  Hide files.
        aliases: [samba_hide_files]
        default: null
        type: str

   sambaHideUnreadable  Hide unreadable files/directories.
        aliases: [samba_hide_unreadable]
        default: false
        type: bool

   sambaHostsAllow  Allowed host/network.
        aliases: [samba_hosts_allow]
        default: []
        elements: str
        type: list

   sambaHostsDeny  Denied host/network.
        aliases: [samba_hosts_deny]
        default: []
        elements: str
        type: list

   sambaInheritAcls  Inherit ACLs.
        aliases: [samba_inherit_acls]
        default: true
        type: bool

   sambaInheritOwner  Create files/directories with the owner of the
                      parent directory.
        aliases: [samba_inherit_owner]
        default: false
        type: bool

   sambaInheritPermissions  Create files/directories with permissions
                            of the parent directory.
        aliases: [samba_inherit_permissions]
        default: false
        type: bool

   sambaInvalidUsers  Invalid users or groups.
        aliases: [samba_invalid_users]
        default: null
        type: str

   sambaLevel2Oplocks  Level 2 oplocks.
        aliases: [samba_level_2_oplocks]
        default: true
        type: bool

   sambaLocking  Locking.
        aliases: [samba_locking]
        default: true
        type: bool

   sambaMSDFSRoot  MSDFS root.
        aliases: [samba_msdfs_root]
        default: false
        type: bool

   sambaName  Windows name. Required if `state=present'.
        aliases: [samba_name]
        default: null
        type: str

   sambaNtAclSupport  NT ACL support.
        aliases: [samba_nt_acl_support]
        default: true
        type: bool

   sambaOplocks  Oplocks.
        aliases: [samba_oplocks]
        default: true
        type: bool

   sambaPostexec  Postexec script.
        aliases: [samba_postexec]
        default: null
        type: str

   sambaPreexec  Preexec script.
        aliases: [samba_preexec]
        default: null
        type: str

   sambaPublic  Allow anonymous read-only access with a guest user.
        aliases: [samba_public]
        default: false
        type: bool

   sambaSecurityMode  Security mode.
        aliases: [samba_security_mode]
        default: '0777'
        type: str

   sambaStrictLocking  Strict locking.
        aliases: [samba_strict_locking]
        default: Auto
        type: str

   sambaVFSObjects  VFS objects.
        aliases: [samba_vfs_objects]
        default: null
        type: str

   sambaValidUsers  Valid users or groups.
        aliases: [samba_valid_users]
        default: null
        type: str

   sambaWriteList  Restrict write access to these users/groups.
        aliases: [samba_write_list]
        default: null
        type: str

   sambaWriteable  Samba write access.
        aliases: [samba_writeable]
        default: true
        type: bool

   state   Whether the share is present or not.
        choices: [present, absent]
        default: present
        type: str

   subtree_checking  Subtree checking.
        default: true
        type: bool

   sync    NFS synchronisation.
        default: sync
        type: str

   writeable  NFS write access.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: partial

[1mAUTHOR[0m: Tobias Rüetschi (@keachi)

[1mEXAMPLES:[0m
- name: Create a share named home on the server ucs.example.com with the path /home
  community.general.udm_share:
    name: home
    path: /home
    host: ucs.example.com
    sambaName: Home

