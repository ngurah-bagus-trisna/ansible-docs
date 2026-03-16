> MODULE [1mcommunity.general.pam_limits[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pam_limits.py)

  The community.general.pam_limits module modifies PAM limits.
  The default file is `/etc/security/limits.conf'.
  For the full documentation, see `man 5 limits.conf'.

[1mOPTIONS[0m (red indicates it is required):

   backup  Create a backup file including the timestamp information so
           you can get the original file back if you somehow clobbered
           it incorrectly.
        default: false
        type: bool

   comment  Comment associated with the limit.
        default: ''
        type: str

   dest    Modify the limits.conf path.
        default: /etc/security/limits.conf
        type: str

   [1mdomain[0m  A username, @groupname, wildcard, UID/GID range.
        type: str

   [1mlimit_item[0m  The limit to be set.
        choices: [core, data, fsize, memlock, nofile, rss, stack, cpu, nproc, as, maxlogins, maxsyslogins,
          priority, locks, sigpending, msgqueue, nice, rtprio, chroot]
        type: str

   [1mlimit_type[0m  Limit type, see `man 5 limits.conf' for an explanation.
        choices: [hard, soft, '-']
        type: str

   use_max  If set to `true', the maximal value will be used or
            conserved.
            If the specified value is superior to the value in the
            file, file content is replaced with the new value, else
            content is not modified.
        default: false
        type: bool

   use_min  If set to `true', the minimal value will be used or
            conserved.
            If the specified value is inferior to the value in the
            file, file content is replaced with the new value, else
            content is not modified.
        default: false
        type: bool

   [1mvalue[0m   The value of the limit.
           Value must either be `unlimited', `infinity' or `-1', all
           of which indicate no limit, or a limit of 0 or larger.
           Value must be a number in the range -20 to 19 inclusive, if
           `limit_item' is set to `nice' or `priority'.
           Refer to the `man 5 limits.conf' manual pages for more
           details.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full
        version_added: 2.0.0
        version_added_collection: community.general

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full
        version_added: 2.0.0
        version_added_collection: community.general

[1mNOTES:[0m
      * If `dest' file does not exist, it is created.

[1mAUTHOR[0m: Sebastien Rohaut (@usawa)

[1mEXAMPLES:[0m
- name: Add or modify nofile soft limit for the user joe
  community.general.pam_limits:
    domain: joe
    limit_type: soft
    limit_item: nofile
    value: 64000

- name: Add or modify fsize hard limit for the user smith. Keep or set the maximal value
  community.general.pam_limits:
    domain: smith
    limit_type: hard
    limit_item: fsize
    value: 1000000
    use_max: true

- name: Add or modify memlock, both soft and hard, limit for the user james with a comment
  community.general.pam_limits:
    domain: james
    limit_type: '-'
    limit_item: memlock
    value: unlimited
    comment: unlimited memory lock for james

- name: Add or modify hard nofile limits for wildcard domain
  community.general.pam_limits:
    domain: '*'
    limit_type: hard
    limit_item: nofile
    value: 39693561

