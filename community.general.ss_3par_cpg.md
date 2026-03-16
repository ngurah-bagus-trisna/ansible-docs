> MODULE [1mcommunity.general.ss_3par_cpg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ss_3par_cpg.py)

  Create and delete CPG on HPE 3PAR.

[1mOPTIONS[0m (red indicates it is required):

   [1mcpg_name[0m  Name of the CPG.
        type: str

   disk_type  Specifies that physical disks must have the specified
              device type.
        choices: [FC, NL, SSD]
        default: null
        type: str

   domain  Specifies the name of the domain in which the object will
           reside.
        default: null
        type: str

   growth_increment  Specifies the growth increment(in MiB, GiB or
                     TiB) the amount of logical disk storage created
                     on each auto-grow operation.
        default: null
        type: str

   growth_limit  Specifies that the autogrow operation is limited to
                 the specified storage amount that sets the growth
                 limit(in MiB, GiB or TiB).
        default: null
        type: str

   growth_warning  Specifies that the threshold(in MiB, GiB or TiB) of
                   used logical disk space when exceeded results in a
                   warning alert.
        default: null
        type: str

   high_availability  Specifies that the layout must support the
                      failure of one port pair, one cage, or one
                      magazine.
        choices: [PORT, CAGE, MAG]
        default: null
        type: str

   raid_type  Specifies the RAID type for the logical disk.
        choices: [R0, R1, R5, R6]
        default: null
        type: str

   secure  Specifies whether the certificate needs to be validated
           while communicating.
        default: false
        type: bool

   set_size  Specifies the set size in the number of chunklets.
        default: null
        type: int

   [1mstate[0m   Whether the specified CPG should exist or not.
        choices: [present, absent]
        type: str

   [1mstorage_system_ip[0m  The storage system IP address.
        type: str

   [1mstorage_system_password[0m  The storage system password.
        type: str

   [1mstorage_system_username[0m  The storage system user name.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  hpe3par_sdk >= 1.0.2. Install using `pip install
        hpe3par_sdk'., WSAPI service should be enabled
        on the 3PAR storage array.


[1mAUTHOR[0m: Farhan Nomani (@farhan7500), Gautham P Hegde (@gautamphegde)

[1mEXAMPLES:[0m
- name: Create CPG sample_cpg
  community.general.ss_3par_cpg:
    storage_system_ip: 10.10.10.1
    storage_system_username: username
    storage_system_password: password
    state: present
    cpg_name: sample_cpg
    domain: sample_domain
    growth_increment: 32000 MiB
    growth_limit: 64000 MiB
    growth_warning: 48000 MiB
    raid_type: R6
    set_size: 8
    high_availability: MAG
    disk_type: FC
    secure: false

- name: Delete CPG sample_cpg
  community.general.ss_3par_cpg:
    storage_system_ip: 10.10.10.1
    storage_system_username: username
    storage_system_password: password
    state: absent
    cpg_name: sample_cpg
    secure: false

