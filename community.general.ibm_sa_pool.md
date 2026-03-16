> MODULE [1mcommunity.general.ibm_sa_pool[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ibm_sa_pool.py)

  This module creates or deletes pools to be used on IBM Spectrum
  Accelerate Family storage systems.

[1mOPTIONS[0m (red indicates it is required):

   domain  Adds the pool to the specified domain.
        default: null
        type: str

   [1mendpoints[0m  The hostname or management IP of Spectrum Accelerate
              storage system.
        type: str

   [1mpassword[0m  Password for username on the Spectrum Accelerate storage
             system.
        type: str

   perf_class  Assigns a perf_class to the pool.
        default: null
        type: str

   [1mpool[0m    Pool name.
        type: str

   size    Pool size in GB.
        default: null
        type: str

   snapshot_size  Pool snapshot size in GB.
        default: null
        type: str

   state   Pool state.
        choices: [present, absent]
        default: present
        type: str

   [1musername[0m  Management user on the Spectrum Accelerate storage
             system.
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
- name: Create new pool.
  community.general.ibm_sa_pool:
    name: pool_name
    size: 300
    state: present
    username: admin
    password: secret
    endpoints: hostdev-system

- name: Delete pool.
  community.general.ibm_sa_pool:
    name: pool_name
    state: absent
    username: admin
    password: secret
    endpoints: hostdev-system

