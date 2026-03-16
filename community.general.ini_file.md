> MODULE [1mcommunity.general.ini_file[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ini_file.py)

  Manage (add, remove, change) individual settings in an INI-style
  file without having to manage the file as a whole with, say,
  ansible.builtin.template or ansible.builtin.assemble.
  Adds missing sections if they do not exist.
  This module adds missing ending newlines to files to keep in line
  with the POSIX standard, even when no other modifications need to be
  applied.

[1mOPTIONS[0m (red indicates it is required):

   allow_no_value  Allow option without value and without '=' symbol.
        default: false
        type: bool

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

   create  If set to `false', the module will fail if the file does
           not already exist.
           By default it will create the file if it is missing.
        default: true
        type: bool

   exclusive  If set to `true' (default), all matching `option' lines
              are removed when `state=absent', or replaced when
              `state=present'.
              If set to `false', only the specified `value'/`values'
              are added when `state=present', or removed when
              `state=absent', and existing ones are not modified.
        default: true
        type: bool

   follow  This flag indicates that filesystem links, if they exist,
           should be followed.
           `follow=true' can modify `path' when combined with
           parameters such as `mode'.
        default: false
        type: bool

   group   Name of the group that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current group of the
           current user unless you are root, in which case it can
           preserve the previous ownership.
        default: null
        type: str

   ignore_spaces  Do not change a line if doing so would only add or
                  remove spaces before or after the `=' symbol.
        default: false
        type: bool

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

   modify_inactive_option  By default the module replaces a commented
                           line that matches the given option.
                           Set this option to `false' to avoid this.
                           This is useful when you want to keep
                           commented example `key=value' pairs for
                           documentation purposes.
        default: true
        type: bool

   no_extra_spaces  Do not insert spaces before and after '=' symbol.
        default: false
        type: bool

   option  If set (required for changing a `value'), this is the name
           of the option.
           May be omitted if adding/removing a whole `section'.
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

   [1mpath[0m    Path to the INI-style file; this file is created if
           required.
        aliases: [dest]
        type: path

   section  Section name in INI file. This is added if `state=present'
            automatically when a single value is being set.
            If being omitted, the `option' will be placed before the
            first `section'.
            Omitting `section' is also required if the config format
            does not support sections.
        default: null
        type: str

   section_has_values  Among possibly multiple sections of the same
                       name, select the first one that contains
                       matching options and values.
                       With `state=present', if a suitable section is
                       not found, a new section will be added,
                       including the required options.
                       With `state=absent', at most one `section' is
                       removed if it contains the values.
        default: null
        elements: dict
        type: list
        suboptions:

           [1moption[0m  Matching `section' must contain this option.
          type: str

           value  Matching `section_has_values[].option' must have
                  this specific value.
          default: null
          type: str

           values  The string value to be associated with an
                   `section_has_values[].option'.
                   Mutually exclusive with
                   `section_has_values[].value'.
                   `section_has_values[].value=v' is equivalent to
                   `section_has_values[].values=[v]'.
          default: null
          elements: str
          type: list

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

   state   If set to `absent' and `exclusive' set to `true' all
           matching `option' lines are removed.
           If set to `absent' and `exclusive' set to `false' the
           specified `option=value' lines are removed, but the other
           `option's with the same name are not touched.
           If set to `present' and `exclusive' set to `false' the
           specified `option=values' lines are added, but the other
           `option's with the same name are not touched.
           If set to `present' and `exclusive' set to `true' all given
           `option=values' lines will be added and the other `option's
           with the same name are removed.
        choices: [absent, present]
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

   value   The string value to be associated with an `option'.
           May be omitted when removing an `option'.
           Mutually exclusive with `values'.
           `value=v' is equivalent to `values=[v]'.
        default: null
        type: str

   values  The string value to be associated with an `option'.
           May be omitted when removing an `option'.
           Mutually exclusive with `value'.
           `value=v' is equivalent to `values=[v]'.
        default: null
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full

[1mNOTES:[0m
      * While it is possible to add an `option' without
        specifying a `value', this makes no sense.
      * As of community.general 3.2.0, UTF-8 BOM markers are
        discarded when reading files.

[1mAUTHOR[0m: Jan-Piet Mens (@jpmens), Ales Nosek (@noseka1)

[1mEXAMPLES:[0m
- name: Ensure "fav=lemonade is in section "[drinks]" in specified file
  community.general.ini_file:
    path: /etc/conf
    section: drinks
    option: fav
    value: lemonade
    mode: '0600'
    backup: true

- name: Ensure "temperature=cold is in section "[drinks]" in specified file
  community.general.ini_file:
    path: /etc/anotherconf
    section: drinks
    option: temperature
    value: cold
    backup: true

- name: Add "beverage=lemon juice" is in section "[drinks]" in specified file
  community.general.ini_file:
    path: /etc/conf
    section: drinks
    option: beverage
    value: lemon juice
    mode: '0600'
    state: present
    exclusive: false

- name: Ensure multiple values "beverage=coke" and "beverage=pepsi" are in section "[drinks]" in specified file
  community.general.ini_file:
    path: /etc/conf
    section: drinks
    option: beverage
    values:
      - coke
      - pepsi
    mode: '0600'
    state: present

- name: Add "beverage=lemon juice" outside a section in specified file
  community.general.ini_file:
    path: /etc/conf
    option: beverage
    value: lemon juice
    state: present

- name: Remove the peer configuration for 10.128.0.11/32
  community.general.ini_file:
    path: /etc/wireguard/wg0.conf
    section: Peer
    section_has_values:
      - option: AllowedIps
        value: 10.128.0.11/32
    mode: '0600'
    state: absent

- name: Add "beverage=lemon juice" outside a section in specified file
  community.general.ini_file:
    path: /etc/conf
    option: beverage
    value: lemon juice
    state: present

- name: Update the public key for peer 10.128.0.12/32
  community.general.ini_file:
    path: /etc/wireguard/wg0.conf
    section: Peer
    section_has_values:
      - option: AllowedIps
        value: 10.128.0.12/32
    option: PublicKey
    value: xxxxxxxxxxxxxxxxxxxx
    mode: '0600'
    state: present

- name: Remove the peer configuration for 10.128.0.11/32
  community.general.ini_file:
    path: /etc/wireguard/wg0.conf
    section: Peer
    section_has_values:
      - option: AllowedIps
        value: 10.4.0.11/32
    mode: '0600'
    state: absent

- name: Update the public key for peer 10.128.0.12/32
  community.general.ini_file:
    path: /etc/wireguard/wg0.conf
    section: Peer
    section_has_values:
      - option: AllowedIps
        value: 10.4.0.12/32
    option: PublicKey
    value: xxxxxxxxxxxxxxxxxxxx
    mode: '0600'
    state: present

