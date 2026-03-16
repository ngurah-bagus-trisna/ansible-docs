> MODULE [1mcommunity.general.beadm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/beadm.py)

  Create, delete or activate ZFS boot environments.
  Mount and unmount ZFS boot environments.

[1mOPTIONS[0m (red indicates it is required):

   description  Associate a description with a new boot environment.
                This option is available only on Solarish platforms.
        default: null
        type: str

   force   Specifies if the unmount should be forced.
        default: false
        type: bool

   mountpoint  Path where to mount the ZFS boot environment.
        default: null
        type: path

   [1mname[0m    ZFS boot environment name.
        aliases: [be]
        type: str

   options  Create the datasets for new BE with specific ZFS
            properties.
            Multiple options can be specified.
            This option is available only on Solarish platforms.
        default: null
        type: str

   snapshot  If specified, the new boot environment will be cloned
             from the given snapshot or inactive boot environment.
        default: null
        type: str

   state   Create or delete ZFS boot environment.
        choices: [absent, activated, mounted, present, unmounted]
        default: present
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

[1mAUTHOR[0m: Adam Števko (@xen0l)

[1mEXAMPLES:[0m
- name: Create ZFS boot environment
  community.general.beadm:
    name: upgrade-be
    state: present

- name: Create ZFS boot environment from existing inactive boot environment
  community.general.beadm:
    name: upgrade-be
    snapshot: be@old
    state: present

- name: Create ZFS boot environment with compression enabled and description "upgrade"
  community.general.beadm:
    name: upgrade-be
    options: "compression=on"
    description: upgrade
    state: present

- name: Delete ZFS boot environment
  community.general.beadm:
    name: old-be
    state: absent

- name: Mount ZFS boot environment on /tmp/be
  community.general.beadm:
    name: BE
    mountpoint: /tmp/be
    state: mounted

- name: Unmount ZFS boot environment
  community.general.beadm:
    name: BE
    state: unmounted

- name: Activate ZFS boot environment
  community.general.beadm:
    name: upgrade-be
    state: activated

[1mRETURN VALUES:[0m

   description  BE description.
        returned: always
        sample: Upgrade from 9.0 to 10.0
        type: str

   force   If forced action is wanted.
        returned: always
        sample: false
        type: bool

   mountpoint  BE mountpoint.
        returned: always
        sample: /mnt/be
        type: str

   name    BE name.
        returned: always
        sample: pre-upgrade
        type: str

   options  BE additional options.
        returned: always
        sample: compression=on
        type: str

   snapshot  ZFS snapshot to create BE from.
        returned: always
        sample: rpool/ROOT/oi-hipster@fresh
        type: str

   state   State of the target.
        returned: always
        sample: present
        type: str

