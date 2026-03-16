> MODULE [1mansible.builtin.mount_facts[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/mount_facts.py)

  Retrieve information about mounts from preferred sources and filter
  the results based on the filesystem type and device.

[1mOPTIONS[0m (red indicates it is required):

   devices  A list of fnmatch patterns to filter mounts by the special
            device or remote file system.
        default: null
        elements: str
        type: list

   fstypes  A list of fnmatch patterns to filter mounts by the type of
            the file system.
        default: null
        elements: str
        type: list

   include_aggregate_mounts  Whether or not the module should return
                             the `aggregate_mounts' list in
                             `ansible_facts'.
                             When this is `null', a warning will be
                             emitted if multiple mounts for the same
                             mount point are found.
        default: null
        type: bool

   mount_binary  The `mount_binary' is used if `sources' contain the
                 value "mount", or if `sources' contains a dynamic
                 source, and none were found (as can be expected on
                 BSD or AIX hosts).
                 Set to `null' to stop after no dynamic file source is
                 found instead.
        default: mount
        type: raw

   on_timeout  The action to take when gathering mount information
               exceeds `timeout'.
        choices: [error, warn, ignore]
        default: error
        type: str

   sources  A list of sources used to determine the mounts. Missing
            file sources (or empty files) are skipped. Repeat sources,
            including symlinks, are skipped.
            The `mount_points' return value contains the first
            definition found for a mount point.
            Additional mounts to the same mount point are available
            from `aggregate_mounts' (if enabled).
            By default, mounts are retrieved from all of the standard
            locations, which have the predefined aliases
            `all'/`static'/`dynamic'.
            `all' contains `dynamic' and `static'.
            `dynamic' contains `/etc/mtab', `/proc/mounts',
            `/etc/mnttab', and the value of `mount_binary' if it is
            not None. This allows platforms like BSD or AIX, which
            don't have an equivalent to `/proc/mounts', to collect the
            current mounts by default. See the `mount_binary' option
            to disable the fall back or configure a different
            executable.
            `static' contains `/etc/fstab', `/etc/vfstab', and
            `/etc/filesystems'. Note that `/etc/filesystems' is
            specific to AIX. The Linux file by this name has a
            different format/purpose and is ignored.
            The value of `mount_binary' can be configured as a source,
            which will cause it to always execute. Depending on the
            other sources configured, this could be
            inefficient/redundant. For example, if `/proc/mounts' and
            `mount' are listed as `sources', Linux hosts will retrieve
            the same mounts twice.
        default: null
        elements: str
        type: list

   timeout  This is the maximum number of seconds to wait for each
            mount to complete. When this is `null', wait indefinitely.
            Configure in conjunction with `on_timeout' to skip
            unresponsive mounts.
            This timeout also applies to the `mount_binary' command to
            list mounts.
            If the module is configured to run during the play's fact
            gathering stage, set a timeout using module_defaults to
            prevent a hang (see example).
        default: null
        type: float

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

[1mAUTHOR[0m: Ansible Core Team, Sloane Hertel (@s-hertel)

[1mEXAMPLES:[0m
- name: Get non-local devices
  mount_facts:
    devices: "[!/]*"

- name: Get FUSE subtype mounts
  mount_facts:
    fstypes:
      - "fuse.*"

- name: Get NFS mounts during gather_facts with timeout
  hosts: all
  gather_facts: true
  vars:
    ansible_facts_modules:
      - ansible.builtin.mount_facts
  module_default:
    ansible.builtin.mount_facts:
      timeout: 10
      fstypes:
        - nfs
        - nfs4

- name: Get mounts from a non-default location
  mount_facts:
    sources:
      - /usr/etc/fstab

- name: Get mounts from the mount binary
  mount_facts:
    sources:
      - mount
    mount_binary: /sbin/mount

[1mRETURN VALUES:[0m

   ansible_facts  An ansible_facts dictionary containing a dictionary
                  of `mount_points' and list of `aggregate_mounts'
                  when enabled.
                  Each key in `mount_points' is a mount point, and the
                  value contains mount information (similar to
                  `ansible_facts["mounts"]'). Each value also contains
                  the key `ansible_context', with details about the
                  source and line(s) corresponding to the parsed mount
                  point.
                  When `aggregate_mounts' are included, the containing
                  dictionaries are the same format as the
                  `mount_point' values.
        returned: on success
        sample:
          aggregate_mounts:
          - ansible_context:
              source: /proc/mounts
              source_data: systemd-1 /proc/sys/fs/binfmt_misc autofs rw,relatime,fd=33,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=33850
                0 0
            block_available: 0
            block_size: 4096
            block_total: 0
            block_used: 0
            device: systemd-1
            dump: 0
            fstype: autofs
            inode_available: 0
            inode_total: 0
            inode_used: 0
            mount: /proc/sys/fs/binfmt_misc
            options: rw,relatime,fd=33,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=33850
            passno: 0
            size_available: 0
            size_total: 0
            uuid: null
          - ansible_context:
              source: /proc/mounts
              source_data: binfmt_misc /proc/sys/fs/binfmt_misc binfmt_misc rw,nosuid,nodev,noexec,relatime
                0 0
            block_available: 0
            block_size: 4096
            block_total: 0
            block_used: 0
            device: binfmt_misc
            dump: 0
            fstype: binfmt_misc
            inode_available: 0
            inode_total: 0
            inode_used: 0
            mount: /proc/sys/fs/binfmt_misc
            options: rw,nosuid,nodev,noexec,relatime
            passno: 0
            size_available: 0
            size_total: 0
            uuid: null
          mount_points:
            /proc/sys/fs/binfmt_misc:
              ansible_context:
                source: /proc/mounts
                source_data: systemd-1 /proc/sys/fs/binfmt_misc autofs rw,relatime,fd=33,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=33850
                  0 0
              block_available: 0
              block_size: 4096
              block_total: 0
              block_used: 0
              device: systemd-1
              dump: 0
              fstype: autofs
              inode_available: 0
              inode_total: 0
              inode_used: 0
              mount: /proc/sys/fs/binfmt_misc
              options: rw,relatime,fd=33,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=33850
              passno: 0
              size_available: 0
              size_total: 0
              uuid: null
        type: dict

