> MODULE [1mcommunity.general.interfaces_file[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/interfaces_file.py)

  Manage (add, remove, change) individual interface options in an
  interfaces-style file without having to manage the file as a whole
  with, say, ansible.builtin.template or ansible.builtin.assemble.
  Interface has to be presented in a file.
  Read information about interfaces from interfaces-styled files.

[1mOPTIONS[0m (red indicates it is required):

   address_family  Address family of the interface, useful if same
                   interface name is used for both `inet' and `inet6'.
        default: null
        type: str

   attributes  The attributes the resulting filesystem object should
               have.
               To get supported flags look at the man page for
               `chattr' on the target system.
               This string should contain the attributes in the same
               order as the one displayed by `lsattr'.
               The `=' operator is assumed as default, otherwise `+'
               or `-' operators need to be included in the string.
        aliases: [attr]
        default: null
        type: str

   backup  Create a backup file including the timestamp information so
           you can get the original file back if you somehow clobbered
           it incorrectly.
        default: false
        type: bool

   dest    Path to the interfaces file.
        default: /etc/network/interfaces
        type: path

   group   Name of the group that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current group of the
           current user unless you are root, in which case it can
           preserve the previous ownership.
        default: null
        type: str

   iface   Name of the interface, required for value changes or option
           remove.
        default: null
        type: str

   mode    The permissions the resulting filesystem object should
           have.
           For those used to `/usr/bin/chmod' remember that modes are
           actually octal numbers. You must give Ansible enough
           information to parse them correctly. For consistent
           results, quote octal numbers (for example, `'644'' or
           `'1777'') so Ansible receives a string and can do its own
           conversion from string into number. Adding a leading zero
           (for example, `0755') works sometimes, but can fail in
           loops and some other circumstances.
           Giving Ansible a number without following either of these
           rules will end up with a decimal number which will have
           unexpected results.
           As of Ansible 1.8, the mode may be specified as a symbolic
           mode (for example, `u+rwx' or `u=rw,g=r,o=r').
           If `mode' is not specified and the destination filesystem
           object [1mdoes not[0m exist, the default `umask' on the
           system will be used when setting the mode for the newly
           created filesystem object.
           If `mode' is not specified and the destination filesystem
           object [1mdoes[0m exist, the mode of the existing
           filesystem object will be used.
           Specifying `mode' is the best way to ensure filesystem
           objects are created with the correct permissions. See
           CVE-2020-1736 for further details.
        default: null
        type: raw

   option  Name of the option, required for value changes or option
           remove.
        default: null
        type: str

   owner   Name of the user that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current user unless you
           are root, in which case it can preserve the previous
           ownership.
           Specifying a numeric username will be assumed to be a user
           ID and not a username. Avoid numeric usernames to avoid
           this confusion.
        default: null
        type: str

   selevel  The level part of the SELinux filesystem object context.
            This is the MLS/MCS attribute, sometimes known as the
            `range'.
            When set to `_default', it will use the `level' portion of
            the policy if available.
        default: null
        type: str

   serole  The role part of the SELinux filesystem object context.
           When set to `_default', it will use the `role' portion of
           the policy if available.
        default: null
        type: str

   setype  The type part of the SELinux filesystem object context.
           When set to `_default', it will use the `type' portion of
           the policy if available.
        default: null
        type: str

   seuser  The user part of the SELinux filesystem object context.
           By default it uses the `system' policy, where applicable.
           When set to `_default', it will use the `user' portion of
           the policy if available.
        default: null
        type: str

   state   If set to `absent' the option or section will be removed if
           present instead of created.
        choices: [present, absent]
        default: present
        type: str

   unsafe_writes  Influence when to use atomic operation to prevent
                  data corruption or inconsistent reads from the
                  target filesystem object.
                  By default this module uses atomic operations to
                  prevent data corruption or inconsistent reads from
                  the target filesystem objects, but sometimes systems
                  are configured or just broken in ways that prevent
                  this. One example is docker mounted filesystem
                  objects, which cannot be updated atomically from
                  inside the container and can only be written in an
                  unsafe manner.
                  This option allows Ansible to fall back to unsafe
                  methods of updating filesystem objects when atomic
                  operations fail (however, it doesn't force Ansible
                  to perform unsafe writes).
                  IMPORTANT! Unsafe writes are subject to race
                  conditions and can lead to data corruption.
        default: false
        type: bool

   value   If `option' is not presented for the `iface' and `state' is
           `present' option will be added. If `option' already exists
           and is not `pre-up', `up', `post-up' or `down', its value
           will be updated. `pre-up', `up', `post-up' and `down'
           options cannot be updated, only adding new options,
           removing existing ones or cleaning the whole option set are
           supported.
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

[1mNOTES:[0m
      * If option is defined multiple times last one will be
        updated but all will be deleted in case of an absent
        state.

[1mAUTHOR[0m: Roman Belyakovsky (@hryamzik)

[1mEXAMPLES:[0m
- name: Set eth1 mtu configuration value to 8000
  community.general.interfaces_file:
    dest: /etc/network/interfaces.d/eth1.cfg
    iface: eth1
    option: mtu
    value: 8000
    backup: true
    state: present
  register: eth1_cfg

[1mRETURN VALUES:[0m

   dest    Destination file/path.
        returned: success
        sample: /etc/network/interfaces
        type: str

   ifaces  Interfaces dictionary.
        returned: success
        type: dict
        contains:

           ifaces  Interface dictionary.
          returned: success
          type: dict
          contains:

             eth0  Name of the interface.
            returned: success
            type: dict
            contains:

               address_family  Interface address family.
              returned: success
              sample: inet
              type: str

               down  List of `down' scripts.
              elements: str
              returned: success
              sample: [route del -net 10.10.10.0/24 gw 10.10.10.1 dev eth1, route del -net 10.10.11.0/24
                  gw 10.10.11.1 dev eth2]
              type: list

               method  Interface method.
              returned: success
              sample: manual
              type: str

               mtu  Other options, all values returned as strings.
              returned: success
              sample: '1500'
              type: str

               post-up  List of `post-up' scripts.
              elements: str
              returned: success
              sample: [route add -net 10.10.10.0/24 gw 10.10.10.1 dev eth1, route add -net 10.10.11.0/24
                  gw 10.10.11.1 dev eth2]
              type: list

               pre-up  List of `pre-up' scripts.
              elements: str
              returned: success
              sample: [route add -net 10.10.10.0/24 gw 10.10.10.1 dev eth1, route add -net 10.10.11.0/24
                  gw 10.10.11.1 dev eth2]
              type: list

               up  List of `up' scripts.
              elements: str
              returned: success
              sample: [route add -net 10.10.10.0/24 gw 10.10.10.1 dev eth1, route add -net 10.10.11.0/24
                  gw 10.10.11.1 dev eth2]
              type: list

