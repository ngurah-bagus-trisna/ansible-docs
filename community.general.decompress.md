> MODULE [1mcommunity.general.decompress[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/decompress.py)

  Decompresses compressed files.
  The source (compressed) file and destination (decompressed) files
  are on the remote host.
  Source file can be deleted after decompression.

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

   dest    The file name of the destination file where the compressed
           file will be decompressed.
           If the destination file exists, it will be truncated and
           overwritten.
           If not specified, the destination filename will be derived
           from `src' by removing the compression format extension.
           For example, if `src' is `/path/to/file.txt.gz' and
           `format' is `gz', `dest' will be `/path/to/file.txt'. If
           the `src' file does not have an extension for the current
           `format', the `dest' filename will be made by appending
           `_decompressed' to the `src' filename. For instance, if
           `src' is `/path/to/file.myextension', the (dest) filename
           will be `/path/to/file.myextension_decompressed'.
        default: null
        type: path

   format  The type of compression to use to decompress.
        choices: [gz, bz2, xz]
        default: gz
        type: str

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

   remove  Remove original compressed file after decompression.
        default: false
        type: bool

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

   [1msrc[0m     Remote absolute path for the file to decompress.
        type: path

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

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  Requires `lzma' (standard library of Python 3) or
        backports.lzma
        <https://pypi.org/project/backports.lzma/>
        (Python 2) if using `xz' format.


[1mAUTHOR[0m: Stanislav Shamilov (@shamilovstas)

[1mEXAMPLES:[0m
- name: Decompress file /path/to/file.txt.gz into /path/to/file.txt (gz compression is used by default)
  community.general.decompress:
    src: /path/to/file.txt.gz
    dest: /path/to/file.txt

- name: Decompress file /path/to/file.txt.gz into /path/to/file.txt
  community.general.decompress:
    src: /path/to/file.txt.gz

- name: Decompress file compressed with bzip2
  community.general.decompress:
    src: /path/to/file.txt.bz2
    dest: /path/to/file.bz2
    format: bz2

- name: Decompress file and delete the compressed file afterwards
  community.general.decompress:
    src: /path/to/file.txt.gz
    dest: /path/to/file.txt
    remove: true

[1mRETURN VALUES:[0m

   dest    Path to decompressed file.
        returned: success
        sample: /path/to/file.txt
        type: str

