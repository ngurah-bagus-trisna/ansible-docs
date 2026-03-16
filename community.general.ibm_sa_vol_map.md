> MODULE [1mcommunity.general.ibm_sa_vol_map[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ibm_sa_vol_map.py)

  This module maps volumes to or unmaps them from the hosts on IBM
  Spectrum Accelerate Family storage systems.

[1mOPTIONS[0m (red indicates it is required):

   cluster  Maps the volume to a cluster.
        default: null
        type: str

   [1mendpoints[0m  The hostname or management IP of Spectrum Accelerate
              storage system.
        type: str

   host    Maps the volume to a host.
        default: null
        type: str

   lun     The LUN identifier.
        default: null
        type: str

   override  Overrides the existing volume mapping.
        default: null
        type: str

   [1mpassword[0m  Password for username on the Spectrum Accelerate storage
             system.
        type: str

   state   When the state is present the volume is mapped. When the
           state is absent, the volume is meant to be unmapped.
        choices: [present, absent]
        default: present
        type: str

   [1musername[0m  Management user on the Spectrum Accelerate storage
             system.
        type: str

   [1mvol[0m     Volume name.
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

[1mNOTES:[0m
      * This module requires pyxcli python library. Use `pip
        install pyxcli' in order to get pyxcli.

[1mREQUIREMENTS:[0m  pyxcli


[1mAUTHOR[0m: Tzur Eliyahu (@tzure)

[1mEXAMPLES:[0m
- name: Map volume to host.
  community.general.ibm_sa_vol_map:
    vol: volume_name
    lun: 1
    host: host_name
    username: admin
    password: secret
    endpoints: hostdev-system
    state: present

- name: Map volume to cluster.
  community.general.ibm_sa_vol_map:
    vol: volume_name
    lun: 1
    cluster: cluster_name
    username: admin
    password: secret
    endpoints: hostdev-system
    state: present

- name: Unmap volume.
  community.general.ibm_sa_vol_map:
    host: host_name
    username: admin
    password: secret
    endpoints: hostdev-system
    state: absent

