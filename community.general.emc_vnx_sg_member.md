> MODULE [1mcommunity.general.emc_vnx_sg_member[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/emc_vnx_sg_member.py)

  This module manages the members of an existing storage group.

[1mOPTIONS[0m (red indicates it is required):

   [1mlunid[0m   LUN ID to be added.
        type: int

   [1mname[0m    Name of the Storage group to manage.
        type: str

   [1msp_address[0m  Address of the SP of target/secondary storage.
        type: str

   sp_password  password for accessing SP.
        default: sysadmin
        type: str

   sp_user  Username for accessing SP.
        default: sysadmin
        type: str

   state   Indicates the desired lunid state.
           `present' ensures specified `lunid' is present in the
           Storage Group.
           `absent' ensures specified `lunid' is absent from Storage
           Group.
        choices: [present, absent]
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

[1mNOTES:[0m
      * The modules prefixed with `emc_vnx' are built to support
        the EMC VNX storage platform.

[1mREQUIREMENTS:[0m  An EMC VNX Storage device., storops (0.5.10 or
        greater). Install using `pip install storops'.


[1mAUTHOR[0m: Luca 'remix_tj' Lorenzetto (@remixtj)

[1mEXAMPLES:[0m
- name: Add lun to storage group
  community.general.emc_vnx_sg_member:
    name: sg01
    sp_address: sp1a.fqdn
    sp_user: sysadmin
    sp_password: sysadmin
    lunid: 100
    state: present

- name: Remove lun from storage group
  community.general.emc_vnx_sg_member:
    name: sg01
    sp_address: sp1a.fqdn
    sp_user: sysadmin
    sp_password: sysadmin
    lunid: 100
    state: absent

[1mRETURN VALUES:[0m

   hluid   LUNID that hosts attached to the storage group will see.
        returned: success
        type: int

