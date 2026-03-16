> MODULE [1mcommunity.general.ibm_sa_domain[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ibm_sa_domain.py)

  This module can be used to add domains to or removes them from IBM
  Spectrum Accelerate Family storage systems.

[1mOPTIONS[0m (red indicates it is required):

   [1mdomain[0m  Name of the domain to be managed.
        type: str

   [1mendpoints[0m  The hostname or management IP of Spectrum Accelerate
              storage system.
        type: str

   hard_capacity  Hard capacity of the domain.
        default: null
        type: str

   ldap_id  LDAP ID to add to the domain.
        default: null
        type: str

   max_cgs  Number of max cgs.
        default: null
        type: str

   max_dms  Number of max dms.
        default: null
        type: str

   max_mirrors  Number of max_mirrors.
        default: null
        type: str

   max_pools  Number of max_pools.
        default: null
        type: str

   max_volumes  Number of max_volumes.
        default: null
        type: str

   [1mpassword[0m  Password for username on the Spectrum Accelerate storage
             system.
        type: str

   perf_class  Add the domain to a performance class.
        default: null
        type: str

   size    Size of the domain.
        default: null
        type: str

   soft_capacity  Soft capacity of the domain.
        default: null
        type: str

   state   The desired state of the domain.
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
- name: Define new domain.
  community.general.ibm_sa_domain:
    domain: domain_name
    size: domain_size
    state: present
    username: admin
    password: secret
    endpoints: hostdev-system

- name: Delete domain.
  community.general.ibm_sa_domain:
    domain: domain_name
    state: absent
    username: admin
    password: secret
    endpoints: hostdev-system

[1mRETURN VALUES:[0m

   msg     Module return status.
        returned: as needed
        sample: domain 'domain_name' created successfully.
        type: str

