> MODULE [1mcommunity.general.archive[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/archive.py)

  Creates or extends an archive.
  The source and archive are on the target host, and the archive
  [4mis not[0m copied to the controller host.
  Source files can be deleted after archival by specifying
  `remove=True'.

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

   dest    The file name of the destination archive. The parent
           directory must exists on the remote host.
           This is required when `path' refers to multiple files by
           either specifying a glob, a directory or multiple paths in
           a list.
           If the destination archive already exists, it will be
           truncated and overwritten.
        default: null
        type: path

   exclude_path  Remote absolute path, glob, or list of paths or globs
                 for the file or files to exclude from `path' list and
                 glob expansion.
                 Use `exclusion_patterns' to instead exclude files or
                 subdirectories below any of the paths from the `path'
                 list.
        default: []
        elements: path
        type: list

   exclusion_patterns  Glob style patterns to exclude files or
                       directories from the resulting archive.
                       This differs from `exclude_path' which applies
                       only to the source paths from `path'.
        default: null
        elements: path
        type: list

   force_archive  Allows you to force the module to treat this as an
                  archive even if only a single file is specified.
                  By default when a single file is specified it is
                  compressed only (not archived).
                  Enable this if you want to use
                  ansible.builtin.unarchive on an archive of a single
                  file created with this module.
        default: false
        type: bool

   format  The type of compression to use.
        choices: [bz2, gz, tar, xz, zip]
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

   [1mpath[0m    Remote absolute path, glob, or list of paths or globs for
           the file or files to compress or archive.
        elements: path
        type: list

   remove  Remove any added source files and trees after adding to
           archive.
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

[1mNOTES:[0m
      * Can produce `gzip', `bzip2', `lzma', and `zip'
        compressed files or archives.
      * This module uses `tarfile', `zipfile', `gzip', and `bz2'
        packages on the target host to create archives. These
        are part of the Python standard library for Python 2 and
        3.

[1mSEE ALSO:[0m
      * Module ansible.builtin.unarchive
           The official documentation on the
           ansible.builtin.unarchive module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/unarchive_module.html

[1mREQUIREMENTS:[0m  Requires `lzma' (standard library of Python 3) or
        backports.lzma
        <https://pypi.org/project/backports.lzma/>
        (Python 2) if using `xz' format.


[1mAUTHOR[0m: Ben Doherty (@bendoh)

[1mEXAMPLES:[0m
- name: Compress directory /path/to/foo/ into /path/to/foo.tgz
  community.general.archive:
    path: /path/to/foo
    dest: /path/to/foo.tgz

- name: Compress regular file /path/to/foo into /path/to/foo.gz and remove it
  community.general.archive:
    path: /path/to/foo
    remove: true

- name: Create a zip archive of /path/to/foo
  community.general.archive:
    path: /path/to/foo
    format: zip

- name: Create a bz2 archive of multiple files, rooted at /path
  community.general.archive:
    path:
      - /path/to/foo
      - /path/wong/foo
    dest: /path/file.tar.bz2
    format: bz2

- name: Create a bz2 archive of a globbed path, while excluding specific dirnames
  community.general.archive:
    path:
      - /path/to/foo/*
    dest: /path/file.tar.bz2
    exclude_path:
      - /path/to/foo/bar
      - /path/to/foo/baz
    format: bz2

- name: Create a bz2 archive of a globbed path, while excluding a glob of dirnames
  community.general.archive:
    path:
      - /path/to/foo/*
    dest: /path/file.tar.bz2
    exclude_path:
      - /path/to/foo/ba*
    format: bz2

- name: Use gzip to compress a single archive (i.e don't archive it first with tar)
  community.general.archive:
    path: /path/to/foo/single.file
    dest: /path/file.gz
    format: gz

- name: Create a tar.gz archive of a single file.
  community.general.archive:
    path: /path/to/foo/single.file
    dest: /path/file.tar.gz
    format: gz
    force_archive: true

[1mRETURN VALUES:[0m

   archived  Any files that were compressed or added to the archive.
        returned: success
        type: list

   arcroot  The archive root.
        returned: always
        type: str

   dest_state  The state of the `dest' file.
               `absent' when the file does not exist.
               `archive' when the file is an archive.
               `compress' when the file is compressed, but not an
               archive.
               `incomplete' when the file is an archive, but some
               files under `path' were not found.
        returned: success
        type: str

   expanded_exclude_paths  The list of matching exclude paths from the
                           exclude_path argument.
        returned: always
        type: list

   expanded_paths  The list of matching paths from paths argument.
        returned: always
        type: list

   missing  Any files that were missing from the source.
        returned: success
        type: list

   state   The state of the input `path'.
        returned: always
        type: str

