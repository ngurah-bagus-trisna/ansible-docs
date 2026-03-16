> MODULE [1mcommunity.general.systemd_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/systemd_info.py)

  This module gathers info about systemd units (services, targets,
  sockets, mount).
  It runs `systemctl list-units' (or processes selected units) and
  collects properties for each unit using `systemctl show'.
  Even if a unit has a `units.loadstate' of `not-found' or `masked',
  it is returned, but only with the minimal properties (`units.name',
  `units.loadstate', `units.activestate', `units.substate').
  When `unitname' and `extra_properties' are used, the module first
  checks if the unit exists, then check if properties exist. If not,
  the module fails.

[1mOPTIONS[0m (red indicates it is required):

   extra_properties  Additional properties to retrieve (appended to
                     the default ones).
                     Note that all property names are converted to
                     lower-case.
        default: []
        elements: str
        type: list

   unitname  List of unit names to process.
             It supports `.service', `.target', `.socket', and
             `.mount' units type.
             Each name must correspond to the full name of the
             `systemd' unit.
        default: []
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mAUTHOR[0m: Marco Noce (@NomakCooper)

[1mEXAMPLES:[0m
---
# Gather info for all systemd services, targets, sockets and mount
- name: Gather all systemd unit info
  community.general.systemd_info:
  register: results

# Gather info for selected units with extra properties.
- name: Gather info for selected unit(s)
  community.general.systemd_info:
    unitname:
      - systemd-journald.service
      - systemd-journald.socket
      - sshd-keygen.target
      - -.mount
    extra_properties:
      - Description
    register: results

[1mRETURN VALUES:[0m

   units   Dictionary of systemd unit info keyed by unit name.
           Additional fields will be returned depending on the value
           of `extra_properties'.
        elements: dict
        returned: success
        sample:
          -.mount:
            activestate: active
            description: Root Mount
            loadstate: loaded
            name: -.mount
            options: rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,noquota
            substate: mounted
            type: xfs
            what: /dev/mapper/cs-root
            where: /
          sshd-keygen.target:
            activestate: active
            description: sshd-keygen.target
            fragmentpath: /usr/lib/systemd/system/sshd-keygen.target
            loadstate: loaded
            name: sshd-keygen.target
            substate: active
            unitfilepreset: disabled
            unitfilestate: static
          systemd-journald.service:
            activestate: active
            description: Journal Service
            execmainpid: '613'
            fragmentpath: /usr/lib/systemd/system/systemd-journald.service
            loadstate: loaded
            mainpid: '613'
            name: systemd-journald.service
            substate: running
            unitfilepreset: disabled
            unitfilestate: static
          systemd-journald.socket:
            activestate: active
            description: Journal Socket
            fragmentpath: /usr/lib/systemd/system/systemd-journald.socket
            loadstate: loaded
            name: systemd-journald.socket
            substate: running
            unitfilepreset: disabled
            unitfilestate: static
        type: dict
        contains:

           activestate  The current active state of the unit.
                        The most common values are `active',
                        `inactive', and `failed', but other values are
                        possible as well.
          returned: always
          sample: active
          type: str

           execmainpid  PID of the ExecStart process of the unit.
          returned: only for `.service' units.
          sample: 799
          type: str

           fragmentpath  Path to the unit's fragment file.
          returned: always except for `.mount' units.
          sample: /usr/lib/systemd/system/systemd-journald.service
          type: str

           loadstate  The state of the unit's configuration load.
                      The most common values are `loaded',
                      `not-found', and `masked', but other values are
                      possible as well.
          returned: always
          sample: loaded
          type: str

           mainpid  PID of the main process of the unit.
          returned: only for `.service' units.
          sample: 798
          type: str

           name  Unit full name.
          returned: always
          sample: systemd-journald.service
          type: str

           options  The mount options.
          returned: only for `.mount' units.
          sample: rw,relatime,noquota
          type: str

           substate  The detailed sub state of the unit.
                     The most common values are `running', `dead',
                     `exited', `failed', `listening', `active', and
                     `mounted', but other values are possible as well.
          returned: always
          sample: running
          type: str

           type  The filesystem type of the mounted device.
          returned: only for `.mount' units.
          sample: ext4
          type: str

           unitfilepreset  The preset configuration state for the unit
                           file.
                           The most common values are `enabled',
                           `disabled', and `static', but other values
                           are possible as well.
          returned: always except for `.mount' units.
          sample: disabled
          type: str

           unitfilestate  The actual configuration state for the unit
                          file.
                          The most common values are `enabled',
                          `disabled', and `static', but other values
                          are possible as well.
          returned: always except for `.mount' units.
          sample: enabled
          type: str

           what  The device that is mounted.
          returned: only for `.mount' units.
          sample: /dev/sda1
          type: str

           where  The mount point where the device is mounted.
          returned: only for `.mount' units.
          sample: /
          type: str

