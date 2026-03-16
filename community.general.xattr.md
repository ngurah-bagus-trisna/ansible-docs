> MODULE [1mcommunity.general.xattr[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/xattr.py)

  Manages filesystem user defined extended attributes.
  Requires that extended attributes are enabled on the target
  filesystem and that the `setfattr'/`getfattr' utilities are present.

[1mOPTIONS[0m (red indicates it is required):

   follow  If `true', dereferences symlinks and sets/gets attributes
           on symlink target, otherwise acts on symlink itself.
        default: true
        type: bool

   key     The name of a specific Extended attribute key to
           set/retrieve.
        default: null
        type: str

   namespace  Namespace of the named name/key.
        default: user
        type: str

   [1mpath[0m    The full path of the file/object to get the facts of.
        aliases: [name]
        type: path

   state   Defines which state you want to do.
           `read' retrieves the current value for a `key'.
           `present' sets `path' to `value', default if value is set.
           `all' dumps all data.
           `keys' retrieves all keys.
           `absent' deletes the key.
        choices: [absent, all, keys, present, read]
        default: read
        type: str

   value   The value to set the named name/key to, it automatically
           sets the `state' to `present'.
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

[1mAUTHOR[0m: Brian Coca (@bcoca)

[1mEXAMPLES:[0m
- name: Obtain the extended attributes of /etc/foo.conf
  community.general.xattr:
    path: /etc/foo.conf

- name: Set the key 'user.foo' to value 'bar'
  community.general.xattr:
    path: /etc/foo.conf
    key: foo
    value: bar

- name: Set the key 'trusted.glusterfs.volume-id' to value '0x817b94343f164f199e5b573b4ea1f914'
  community.general.xattr:
    path: /mnt/bricks/brick1
    namespace: trusted
    key: glusterfs.volume-id
    value: "0x817b94343f164f199e5b573b4ea1f914"

- name: Remove the key 'user.foo'
  community.general.xattr:
    path: /etc/foo.conf
    key: foo
    state: absent

- name: Remove the key 'trusted.glusterfs.volume-id'
  community.general.xattr:
    path: /mnt/bricks/brick1
    namespace: trusted
    key: glusterfs.volume-id
    state: absent

