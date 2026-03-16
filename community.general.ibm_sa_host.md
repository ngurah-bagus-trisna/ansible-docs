> MODULE [1mcommunity.general.ibm_sa_host[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ibm_sa_host.py)

  This module adds hosts to or removes them from IBM Spectrum
  Accelerate Family storage systems.

[1mOPTIONS[0m (red indicates it is required):

   cluster  The name of the cluster to include the host.
        default: null
        type: str

   domain  The domains the cluster will be attached to. To include
           more than one domain, separate domain names with commas. To
           include all existing domains, use an asterisk (`*').
        default: null
        type: str

   [1mendpoints[0m  The hostname or management IP of Spectrum Accelerate
              storage system.
        type: str

   [1mhost[0m    Host name.
        type: str

   iscsi_chap_name  The host's CHAP name identifier.
        default: null
        type: str

   iscsi_chap_secret  The password of the initiator used to
                      authenticate to the system when CHAP is enable.
        default: null
        type: str

   [1mpassword[0m  Password for username on the Spectrum Accelerate storage
             system.
        type: str

   state   Host state.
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
- name: Define new host.
  community.general.ibm_sa_host:
    host: host_name
    state: present
    username: admin
    password: secret
    endpoints: hostdev-system

- name: Delete host.
  community.general.ibm_sa_host:
    host: host_name
    state: absent
    username: admin
    password: secret
    endpoints: hostdev-system

