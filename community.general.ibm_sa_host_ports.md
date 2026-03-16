> MODULE [1mcommunity.general.ibm_sa_host_ports[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ibm_sa_host_ports.py)

  This module adds ports to or removes them from the hosts on IBM
  Spectrum Accelerate Family storage systems.

[1mOPTIONS[0m (red indicates it is required):

   [1mendpoints[0m  The hostname or management IP of Spectrum Accelerate
              storage system.
        type: str

   fcaddress  Fiber channel address.
        default: null
        type: str

   [1mhost[0m    Host name.
        type: str

   iscsi_name  The iSCSI initiator name.
        default: null
        type: str

   num_of_visible_targets  Number of visible targets.
        default: null
        type: str

   [1mpassword[0m  Password for username on the Spectrum Accelerate storage
             system.
        type: str

   state   Host ports state.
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
- name: Add ports for host.
  community.general.ibm_sa_host_ports:
    host: test_host
    iscsi_name: iqn.1994-05.com***
    username: admin
    password: secret
    endpoints: hostdev-system
    state: present

- name: Remove ports for host.
  community.general.ibm_sa_host_ports:
    host: test_host
    iscsi_name: iqn.1994-05.com***
    username: admin
    password: secret
    endpoints: hostdev-system
    state: absent

