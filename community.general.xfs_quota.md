> MODULE [1mcommunity.general.xfs_quota[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/xfs_quota.py)

  Configure quotas on XFS filesystems.
  Before using this module /etc/projects and /etc/projid need to be
  configured.

[1mOPTIONS[0m (red indicates it is required):

   bhard   Hard blocks quota limit.
           This argument supports human readable sizes.
        default: null
        type: str

   bsoft   Soft blocks quota limit.
           This argument supports human readable sizes.
        default: null
        type: str

   ihard   Hard inodes quota limit.
        default: null
        type: int

   isoft   Soft inodes quota limit.
        default: null
        type: int

   [1mmountpoint[0m  The mount point on which to apply the quotas.
        type: str

   name    The name of the user, group or project to apply the quota
           to, if other than default.
        default: null
        type: str

   rtbhard  Hard realtime blocks quota limit.
            This argument supports human readable sizes.
        default: null
        type: str

   rtbsoft  Soft realtime blocks quota limit.
            This argument supports human readable sizes.
        default: null
        type: str

   state   Whether to apply the limits or remove them.
           When removing limit, they are set to 0, and not quite
           removed.
        choices: [present, absent]
        default: present
        type: str

   [1mtype[0m    The XFS quota type.
        choices: [user, group, project]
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

[1mREQUIREMENTS:[0m  xfsprogs


[1mAUTHOR[0m: William Leemans (@bushvin)

[1mEXAMPLES:[0m
- name: Set default project soft and hard limit on /opt of 1g
  community.general.xfs_quota:
    type: project
    mountpoint: /opt
    bsoft: 1g
    bhard: 1g
    state: present

- name: Remove the default limits on /opt
  community.general.xfs_quota:
    type: project
    mountpoint: /opt
    state: absent

- name: Set default soft user inode limits on /home of 1024 inodes and hard of 2048
  community.general.xfs_quota:
    type: user
    mountpoint: /home
    isoft: 1024
    ihard: 2048

[1mRETURN VALUES:[0m

   bhard   The current `bhard' setting in bytes.
        returned: always
        sample: 1024
        type: int

   bsoft   The current `bsoft' setting in bytes.
        returned: always
        sample: 1024
        type: int

   ihard   The current `ihard' setting in bytes.
        returned: always
        sample: 100
        type: int

   isoft   The current `isoft' setting in bytes.
        returned: always
        sample: 100
        type: int

   rtbhard  The current `rtbhard' setting in bytes.
        returned: always
        sample: 1024
        type: int

   rtbsoft  The current `rtbsoft' setting in bytes.
        returned: always
        sample: 1024
        type: int

