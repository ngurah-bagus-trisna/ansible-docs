> MODULE [1mcommunity.general.filesize[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/filesize.py)

  This module is a simple wrapper around `dd' to create, extend or
  truncate a file, given its size. It can be used to manage swap files
  (that require contiguous blocks) or alternatively, huge sparse
  files.

[1mOPTIONS[0m (red indicates it is required):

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

   blocksize  Size of blocks, in bytes if not followed by a
              multiplicative suffix.
              The numeric value (before the unit) [1mMUST[0m be an
              integer (or a `float' if it equals an integer).
              If not set, the size of blocks is guessed from the OS
              and commonly results in `512' or `4096' bytes, that is
              used internally by the module or when `size' has no
              unit.
        default: null
        type: raw

   force   Whether or not to overwrite the file if it exists, in other
           words, to truncate it from 0. When `true', the module is
           not idempotent, that means it always reports
           `changed=true'.
           `force=true' and `sparse=true' are mutually exclusive.
        default: false
        type: bool

   group   Name of the group that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current group of the
           current user unless you are root, in which case it can
           preserve the previous ownership.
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

   [1mpath[0m    Path of the regular file to create or resize.
        type: path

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

   [1msize[0m    Requested size of the file.
           The value is a number (either `int' or `float') optionally
           followed by a multiplicative suffix, that can be one of `B'
           (bytes), `KB' or `kB' (= 1000B), `MB' or `mB' (= 1000kB),
           `GB' or `gB' (= 1000MB), and so on for `T', `P', `E', `Z'
           and `Y'; or alternatively one of `K', `k' or `KiB' (=
           1024B); `M', `m' or `MiB' (= 1024KiB); `G', `g' or `GiB' (=
           1024MiB); and so on.
           If the multiplicative suffix is not provided, the value is
           treated as an integer number of blocks of `blocksize' bytes
           each (float values are rounded to the closest integer).
           When the `size' value is equal to the current file size,
           does nothing.
           When the `size' value is bigger than the current file size,
           bytes from `source' (if `sparse' is not `false') are
           appended to the file without truncating it, in other words,
           without modifying the existing bytes of the file.
           When the `size' value is smaller than the current file
           size, it is truncated to the requested value without
           modifying bytes before this value.
           That means that a file of any arbitrary size can be grown
           to any other arbitrary size, and then resized down to its
           initial size without modifying its initial content.
        type: raw

   source  Device or file that provides input data to provision the
           file.
           This parameter is ignored when `sparse=true'.
        default: /dev/zero
        type: path

   sparse  Whether or not the file to create should be a sparse file.
           This option is effective only on newly created files, or
           when growing a file, only for the bytes to append.
           This option is not supported on OSes or filesystems not
           supporting sparse files.
           `force=true' and `sparse=true' are mutually exclusive.
        default: false
        type: bool

   unsafe_writes  This option is silently ignored. This module always
                  modifies file size in-place.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full

[1mSEE ALSO:[0m
      * dd(1) manpage for Linux
           Manual page of the GNU/Linux's dd implementation
           (from GNU coreutils).
           https://man7.org/linux/man-pages/man1/dd.1.html
      * dd(1) manpage for IBM AIX
           Manual page of the IBM AIX's dd implementation.
           https://www.ibm.com/support/knowledgecenter/ssw_aix_72/d_commands/dd.html
      * dd(1) manpage for Mac OSX
           Manual page of the Mac OSX's dd implementation.
           https://www.unix.com/man-page/osx/1/dd/
      * dd(1M) manpage for Solaris
           Manual page of the Oracle Solaris's dd
           implementation.
           https://docs.oracle.com/cd/E36784_01/html/E36871/dd-1m.html
      * dd(1) manpage for FreeBSD
           Manual page of the FreeBSD's dd implementation.
           https://www.freebsd.org/cgi/man.cgi?dd(1)
      * dd(1) manpage for OpenBSD
           Manual page of the OpenBSD's dd implementation.
           https://man.openbsd.org/dd
      * dd(1) manpage for NetBSD
           Manual page of the NetBSD's dd implementation.
           https://man.netbsd.org/dd.1
      * busybox(1) manpage for Linux
           Manual page of the GNU/Linux's busybox, that provides
           its own dd implementation.
           https://www.unix.com/man-page/linux/1/busybox

[1mREQUIREMENTS:[0m  dd (Data Duplicator) in PATH


[1mAUTHOR[0m: quidame (@quidame)

[1mEXAMPLES:[0m
- name: Create a file of 1G filled with null bytes
  community.general.filesize:
    path: /var/bigfile
    size: 1G

- name: Extend the file to 2G (2*1024^3)
  community.general.filesize:
    path: /var/bigfile
    size: 2G

- name: Reduce the file to 2GB (2*1000^3)
  community.general.filesize:
    path: /var/bigfile
    size: 2GB

- name: Fill a file with random bytes for backing a LUKS device
  community.general.filesize:
    path: ~/diskimage.luks
    size: 512.0 MiB
    source: /dev/urandom

- name: Take a backup of MBR boot code into a file, overwriting it if it exists
  community.general.filesize:
    path: /media/sdb1/mbr.bin
    size: 440B
    source: /dev/sda
    force: true

- name: Create/resize a sparse file of/to 8TB
  community.general.filesize:
    path: /var/local/sparsefile
    size: 8TB
    sparse: true

- name: Create a file with specific size and attributes, to be used as swap space
  community.general.filesize:
    path: /var/swapfile
    size: 2G
    blocksize: 512B
    mode: u=rw,go=
    owner: root
    group: root

[1mRETURN VALUES:[0m

   cmd     Command executed to create or resize the file.
        returned: when changed or failed
        sample: /usr/bin/dd if=/dev/zero of=/var/swapfile bs=1048576 seek=3072 count=1024
        type: str

   filesize  Dictionary of sizes related to the file.
        returned: always
        type: dict
        contains:

           blocks  Number of blocks in the file.
          sample: 500
          type: int

           blocksize  Size of the blocks in bytes.
          sample: 1024
          type: int

           bytes  Size of the file, in bytes, as the product of
                  `filesize.blocks' and `filesize.blocksize'.
          sample: 512000
          type: int

           iec  Size of the file, in human-readable format, following
                IEC standard.
          sample: 500.0 KiB
          type: str

           si  Size of the file, in human-readable format, following
               SI standard.
          sample: 512.0 kB
          type: str

   path    Realpath of the file if it is a symlink, otherwise the same
           than module's param.
        returned: always
        sample: /var/swap0
        type: str

   size_diff  Difference (positive or negative) between old size and
              new size, in bytes.
        returned: always
        sample: -1234567890
        type: int

