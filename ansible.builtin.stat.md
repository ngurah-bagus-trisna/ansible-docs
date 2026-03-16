> MODULE [1mansible.builtin.stat[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/stat.py)

  Retrieves facts for a file similar to the Linux/Unix `stat' command.
  For Windows targets, use the ansible.windows.win_stat module
  instead.

[1mOPTIONS[0m (red indicates it is required):

   checksum_algorithm  Algorithm to determine checksum of file.
                       Will throw an error if the host is unable to
                       use specified algorithm.
                       The remote host has to support the hashing
                       method specified, `md5' can be unavailable if
                       the host is FIPS-140 compliant.
                       Availability might be restricted by the target
                       system, for example FIPS systems won't allow
                       md5 use
        aliases: [checksum, checksum_algo]
        choices: [md5, sha1, sha224, sha256, sha384, sha512]
        default: sha1
        type: str

   follow  Whether to follow symlinks.
        default: false
        type: bool

   get_attributes  Get file attributes using lsattr tool if present.
        aliases: [attr, attributes]
        default: true
        type: bool

   get_checksum  Whether to return a checksum of the file.
        default: true
        type: bool

   get_mime  Use file magic and return data about the nature of the
             file. This uses the `file' utility found on most
             Linux/Unix systems.
             This will add both `stat.mimetype' and `stat.charset'
             fields to the return, if possible.
             In Ansible 2.3 this option changed from `mime' to
             `get_mime' and the default changed to `true'.
        aliases: [mime, mime_type, mime-type]
        default: true
        type: bool

   get_selinux_context  Get file SELinux context in a list `[user,
                        role, type, range]', and will get `[None,
                        None, None, None]' if it is not possible to
                        retrieve the context, either because it does
                        not exist or some other issue.
        default: false
        type: bool

   [1mpath[0m    The full path of the file/object to get the facts of.
        aliases: [dest, name]
        type: path

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mSEE ALSO:[0m
      * Module ansible.builtin.file
           The official documentation on the
           ansible.builtin.file module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/file_module.html
      * Module ansible.windows.win_stat

[1mAUTHOR[0m: Bruce Pennypacker (@bpennypacker)

[1mEXAMPLES:[0m
# Obtain the stats of /etc/foo.conf, and check that the file still belongs
# to 'root'. Fail otherwise.
- name: Get stats of a file
  ansible.builtin.stat:
    path: /etc/foo.conf
  register: st
- name: Fail if the file does not belong to 'root'
  ansible.builtin.fail:
    msg: "Whoops! file ownership has changed"
  when: st.stat.pw_name != 'root'

# Determine if a path exists and is a symlink. Note that if the path does
# not exist, and we test sym.stat.islnk, it will fail with an error. So
# therefore, we must test whether it is defined.
# Run this to understand the structure, the skipped ones do not pass the
# check performed by 'when'
- name: Get stats of the FS object
  ansible.builtin.stat:
    path: /path/to/something
  register: sym

- name: Print a debug message
  ansible.builtin.debug:
    msg: "islnk isn't defined (path doesn't exist)"
  when: sym.stat.islnk is not defined

- name: Print a debug message
  ansible.builtin.debug:
    msg: "islnk is defined (path must exist)"
  when: sym.stat.islnk is defined

- name: Print a debug message
  ansible.builtin.debug:
    msg: "Path exists and is a symlink"
  when: sym.stat.islnk is defined and sym.stat.islnk

- name: Print a debug message
  ansible.builtin.debug:
    msg: "Path exists and isn't a symlink"
  when: sym.stat.islnk is defined and sym.stat.islnk == False


# Determine if a path exists and is a directory.  Note that we need to test
# both that p.stat.isdir actually exists, and also that it's set to true.
- name: Get stats of the FS object
  ansible.builtin.stat:
    path: /path/to/something
  register: p
- name: Print a debug message
  ansible.builtin.debug:
    msg: "Path exists and is a directory"
  when: p.stat.isdir is defined and p.stat.isdir

- name: Do not calculate the checksum
  ansible.builtin.stat:
    path: /path/to/myhugefile
    get_checksum: no

- name: Use sha256 to calculate the checksum
  ansible.builtin.stat:
    path: /path/to/something
    checksum_algorithm: sha256

[1mRETURN VALUES:[0m

   stat    Dictionary containing all the stat data, some platforms
           might add additional fields.
        returned: success
        type: dict
        contains:

           atime  Time of last access
          returned: success, path exists and user can read stats
          sample: 1424348972.575
          type: float

           attributes  list of file attributes
          returned: success, path exists and user can execute the path
          sample: [immutable, extent]
          type: list
          added in: version 2.3 of ansible-core

           charset  file character set or encoding
          returned: success, path exists and user can read stats and installed python supports
            it and the `get_mime' option was `true', will return `unknown' on error.
          sample: us-ascii
          type: str

           checksum  hash of the file
          returned: success, path exists, user can read stats, path supports hashing and supplied
            checksum algorithm is available
          sample: 50ba294cdf28c0d5bcde25708df53346825a429f
          type: str

           ctime  Time of last metadata update or creation (depends on
                  OS)
          returned: success, path exists and user can read stats
          sample: 1424348972.575
          type: float

           dev  Device the inode resides on
          returned: success, path exists and user can read stats
          sample: 33
          type: int

           executable  Tells you if the invoking user has execute
                       permission on the path
          returned: success, path exists and user can execute the path
          sample: false
          type: bool
          added in: version 2.2 of ansible-core

           exists  If the destination path actually exists or not
          returned: success
          sample: true
          type: bool

           gid  Numeric id representing the group of the owner
          returned: success, path exists and user can read stats
          sample: 1003
          type: int

           gr_name  Group name of owner
          returned: success, path exists, user can read stats, owner group can be looked up
            and installed python supports it
          sample: www-data
          type: str

           inode  Inode number of the path
          returned: success, path exists and user can read stats
          sample: 12758
          type: int

           isblk  Tells you if the path is a block device
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           ischr  Tells you if the path is a character device
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           isdir  Tells you if the path is a directory
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           isfifo  Tells you if the path is a named pipe
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           isgid  Tells you if the invoking user's group id matches
                  the owner's group id
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           islnk  Tells you if the path is a symbolic link
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           isreg  Tells you if the path is a regular file
          returned: success, path exists and user can read stats
          sample: true
          type: bool

           issock  Tells you if the path is a unix domain socket
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           isuid  Tells you if the invoking user's id matches the
                  owner's id
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           lnk_source  Target of the symlink normalized for the remote
                       filesystem
          returned: success, path exists and user can read stats and the path is a symbolic
            link
          sample: /home/foobar/21102015-1445431274-908472971
          type: str

           lnk_target  Target of the symlink.  Note that relative
                       paths remain relative
          returned: success, path exists and user can read stats and the path is a symbolic
            link
          sample: ../foobar/21102015-1445431274-908472971
          type: str
          added in: version 2.4 of ansible-core

           mimetype  file magic data or mime-type
          returned: success, path exists and user can read stats and installed python supports
            it and the `get_mime' option was `true', will return `unknown' on error.
          sample: application/pdf; charset=binary
          type: str

           mode  Unix permissions of the file in octal representation
                 as a string
          returned: success, path exists and user can read stats
          sample: 1755
          type: str

           mtime  Time of last modification
          returned: success, path exists and user can read stats
          sample: 1424348972.575
          type: float

           nlink  Number of links to the inode (hard links)
          returned: success, path exists and user can read stats
          sample: 1
          type: int

           path  The full path of the file/object to get the facts of
          returned: success and if path exists
          sample: /path/to/file
          type: str

           pw_name  User name of owner
          returned: success, path exists, user can read stats, owner name can be looked up and
            installed python supports it
          sample: httpd
          type: str

           readable  Tells you if the invoking user has the right to
                     read the path
          returned: success, path exists and user can read the path
          sample: false
          type: bool
          added in: version 2.2 of ansible-core

           rgrp  Tells you if the owner's group has read permission
          returned: success, path exists and user can read stats
          sample: true
          type: bool

           roth  Tells you if others have read permission
          returned: success, path exists and user can read stats
          sample: true
          type: bool

           rusr  Tells you if the owner has read permission
          returned: success, path exists and user can read stats
          sample: true
          type: bool

           selinux_context  The SELinux context of a path
          returned: success, path exists and user can execute the path
          sample: [user, role, type, range]
          type: list
          added in: version 2.20 of ansible-core

           size  Size in bytes for a plain file, amount of data for
                 some special files
          returned: success, path exists and user can read stats
          sample: 203
          type: int

           uid  Numeric id representing the file owner
          returned: success, path exists and user can read stats
          sample: 1003
          type: int

           version  The version/generation attribute of a file
                    according to the filesystem
          returned: success, path exists, user can execute the path, lsattr is available and
            filesystem supports
          sample: '381700746'
          type: str
          added in: version 2.3 of ansible-core

           wgrp  Tells you if the owner's group has write permission
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           woth  Tells you if others have write permission
          returned: success, path exists and user can read stats
          sample: false
          type: bool

           writeable  Tells you if the invoking user has the right to
                      write the path
          returned: success, path exists and user can write the path
          sample: false
          type: bool
          added in: version 2.2 of ansible-core

           wusr  Tells you if the owner has write permission
          returned: success, path exists and user can read stats
          sample: true
          type: bool

           xgrp  Tells you if the owner's group has execute permission
          returned: success, path exists and user can read stats
          sample: true
          type: bool

           xoth  Tells you if others have execute permission
          returned: success, path exists and user can read stats
          sample: true
          type: bool

           xusr  Tells you if the owner has execute permission
          returned: success, path exists and user can read stats
          sample: true
          type: bool

