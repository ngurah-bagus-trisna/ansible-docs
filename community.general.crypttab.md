> MODULE [1mcommunity.general.crypttab[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/crypttab.py)

  Control Linux encrypted block devices that are set up during system
  boot in `/etc/crypttab'.

[1mOPTIONS[0m (red indicates it is required):

   backing_device  Path to the underlying block device or file, or the
                   UUID of a block-device prefixed with `UUID='.
        default: null
        type: str

   [1mname[0m    Name of the encrypted block device as it appears in the
           `/etc/crypttab' file, or optionally prefixed with
           `/dev/mapper/', as it appears in the filesystem.
           `/dev/mapper/' will be stripped from `name'.
        type: str

   opts    A comma-delimited list of options. See `crypttab(5)' for
           details.
        default: null
        type: str

   password  Encryption password, the path to a file containing the
             password, or `-' or unset if the password should be
             entered at boot.
        default: null
        type: path

   path    Path to file to use instead of `/etc/crypttab'.
           This might be useful in a chroot environment.
        default: /etc/crypttab
        type: path

   [1mstate[0m   Use `present' to add a line to `/etc/crypttab' or update
           its definition if already present.
           Use `absent' to remove a line with matching `name'.
           Use `opts_present' to add options to those already present;
           options with different values will be updated.
           Use `opts_absent' to remove options from the existing set.
        choices: [absent, opts_absent, opts_present, present]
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

[1mAUTHOR[0m: Steve (@groks)

[1mEXAMPLES:[0m
- name: Set the options explicitly a device which must already exist
  community.general.crypttab:
    name: luks-home
    state: present
    opts: discard,cipher=aes-cbc-essiv:sha256

- name: Add the 'discard' option to any existing options for all devices
  community.general.crypttab:
    name: '{{ item.device }}'
    state: opts_present
    opts: discard
  loop: '{{ ansible_mounts }}'
  when: "'/dev/mapper/luks-' in {{ item.device }}"

