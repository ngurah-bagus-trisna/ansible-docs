> MODULE [1mansible.builtin.unarchive[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/unarchive.py)

  The ansible.builtin.unarchive module unpacks an archive. It will not
  unpack a compressed file that does not contain an archive.
  By default, it will copy the source file from the local system to
  the target before unpacking.
  Set `remote_src=yes' to unpack an archive which already exists on
  the target.
  If checksum validation is desired, use ansible.builtin.get_url or
  ansible.builtin.uri instead to fetch the file and set
  `remote_src=yes'.
  For Windows targets, use the community.windows.win_unzip module
  instead.

[1m  * note:[0m This module has a corresponding action plugin.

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

   copy    If true, the file is copied from local controller to the
           managed (remote) node, otherwise, the plugin will look for
           src archive on the managed machine.
           This option has been deprecated in favor of `remote_src'.
           This option is mutually exclusive with `remote_src'.
        default: true
        type: bool

   creates  If the specified absolute path (file or directory) already
            exists, this step will [1mnot[0m be run.
            The specified absolute path (file or directory) must be
            below the base path given with `dest'.
        default: null
        type: path

   decrypt  This option controls the auto-decryption of source files
            using vault.
        default: true
        type: bool

   [1mdest[0m    Remote absolute path where the archive should be unpacked.
           The given path must exist. Base directory is not created by
           this module.
        type: path

   exclude  List the directory and file entries that you would like to
            exclude from the unarchive action.
            Mutually exclusive with `include'.
        default: []
        elements: str
        type: list

   extra_opts  Specify additional options by passing in an array.
               Each space-separated command-line option should be a
               new element of the array. See examples.
               Command-line options with multiple elements must use
               multiple lines in the array, one for each element.
        default: []
        elements: str
        type: list

   group   Name of the group that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current group of the
           current user unless you are root, in which case it can
           preserve the previous ownership.
        default: null
        type: str

   include  List of directory and file entries that you would like to
            extract from the archive. If `include' is not empty, only
            files listed here will be extracted.
            Mutually exclusive with `exclude'.
        default: []
        elements: str
        type: list

   io_buffer_size  Size of the volatile memory buffer that is used for
                   extracting files from the archive in bytes.
        default: 65536
        type: int

   keep_newer  Do not replace existing files that are newer than files
               from the archive.
        default: false
        type: bool

   list_files  If set to True, return the list of files that are
               contained in the tarball.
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

   remote_src  Set to `true' to indicate the archived file is already
               on the remote system and not local to the Ansible
               controller.
               This option is mutually exclusive with `copy'.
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

   [1msrc[0m     If `remote_src=no' (default), local path to archive file to
           copy to the target server; can be absolute or relative. If
           `remote_src=yes', path on the target server to existing
           archive file to unpack.
           If `remote_src=yes' and `src' contains `://', the remote
           machine will download the file from the URL first.
           (version_added 2.0). This is only for simple cases, for
           full download support use the ansible.builtin.get_url
           module.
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

   validate_certs  This only applies if using a https URL as the
                   source of the file.
                   This should only set to `false' used on personally
                   controlled sites using self-signed certificate.
                   Prior to 2.2 the code worked as if this was set to
                   `true'.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: none

        [4mbypass_host_loop:[0m
        description:
        - Forces a 'global' task that does not execute per host, this bypasses per host templating
          and serial, throttle and other loop considerations
        - Conditionals will work as if `run_once' is being used, variables used will be from
          the first available host
        - This action will not work normally outside of lockstep strategies
        support: none

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        details: Not supported for gzipped tar files.
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        details: Uses gtar's `--diff' arg to calculate if changed or not. If this `arg'
          is not supported, it will always unpack the archive.
        support: partial

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

        [4msafe_file_operations:[0m
        description: Uses Ansible's strict file operation functions to ensure proper permissions
          and avoid data corruption
        support: none

        [4mvault:[0m
        description: Can automatically decrypt Ansible vaulted files
        support: full

[1mNOTES:[0m
      * Requires `zipinfo' and `gtar'/`unzip' command on target
        host.
      * Requires `zstd' command on target host to expand
        [4m.tar.zst[0m files.
      * Can handle [4m.zip[0m files using `unzip' as well as
        [4m.tar[0m, [4m.tar.gz[0m, [4m.tar.bz2[0m,
        [4m.tar.xz[0m, and [4m.tar.zst[0m files using
        `gtar'.
      * Does not handle [4m.gz[0m files, [4m.bz2[0m files,
        [4m.xz[0m, or [4m.zst[0m files that do not contain a
        [4m.tar[0m archive.
      * Existing files/directories in the destination which are
        not in the archive are not touched. This is the same
        behavior as a normal archive extraction.
      * Existing files/directories in the destination which are
        not in the archive are ignored for purposes of deciding
        if the archive should be unpacked or not.

[1mSEE ALSO:[0m
      * Module community.general.archive
      * Module community.general.iso_extract
      * Module community.windows.win_unzip

[1mAUTHOR[0m: Michael DeHaan

[1mTODO[0m: Re-implement tar support using native tarfile module., Re-implement zip support using native zipfile module.

[1mEXAMPLES:[0m
- name: Extract foo.tgz into /var/lib/foo
  ansible.builtin.unarchive:
    src: foo.tgz
    dest: /var/lib/foo

- name: Unarchive a file that is already on the remote machine
  ansible.builtin.unarchive:
    src: /tmp/foo.zip
    dest: /usr/local/bin
    remote_src: yes

- name: Unarchive a file that needs to be downloaded (added in 2.0)
  ansible.builtin.unarchive:
    src: https://example.com/example.zip
    dest: /usr/local/bin
    remote_src: yes

- name: Unarchive a file with extra options
  ansible.builtin.unarchive:
    src: /tmp/foo.zip
    dest: /usr/local/bin
    extra_opts:
    - --transform
    - s/^xxx/yyy/

[1mRETURN VALUES:[0m

   dest    Path to the destination directory.
        returned: always
        sample: /opt/software
        type: str

   files   List of all the files in the archive.
        returned: When `list_files' is `True'
        sample: '["file1", "file2"]'
        type: list

   gid     Numerical ID of the group that owns the destination
           directory.
        returned: always
        sample: 1000
        type: int

   group   Name of the group that owns the destination directory.
        returned: always
        sample: librarians
        type: str

   handler  Archive software handler used to extract and decompress
            the archive.
        returned: always
        sample: TgzArchive
        type: str

   mode    String that represents the octal permissions of the
           destination directory.
        returned: always
        sample: '0755'
        type: str

   owner   Name of the user that owns the destination directory.
        returned: always
        sample: paul
        type: str

   size    The size of destination directory in bytes. Does not
           include the size of files or subdirectories contained
           within.
        returned: always
        sample: 36
        type: int

   src     The source archive's path.
           If `src' was a remote web URL, or from the local ansible
           controller, this shows the temporary location where the
           download was stored.
        returned: always
        sample: /home/paul/test.tar.gz
        type: str

   state   State of the destination. Effectively always "directory".
        returned: always
        sample: directory
        type: str

   uid     Numerical ID of the user that owns the destination
           directory.
        returned: always
        sample: 1000
        type: int

