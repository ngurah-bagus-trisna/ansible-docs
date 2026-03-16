> MODULE [1mcommunity.general.nictagadm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/nictagadm.py)

  Create or delete nic tags on SmartOS systems.

[1mOPTIONS[0m (red indicates it is required):

   etherstub  Specifies that the nic tag will be attached to a created
              `etherstub'.
              Parameter `etherstub' is mutually exclusive with both
              `mtu', and `mac'.
        default: false
        type: bool

   force   When `state=absent' this switch will use the `-f' parameter
           and delete the nic tag regardless of existing VMs.
        default: false
        type: bool

   mac     Specifies the `mac' address to attach the nic tag to when
           not creating an `etherstub'.
           Parameters `mac' and `etherstub' are mutually exclusive.
        default: null
        type: str

   mtu     Specifies the size of the `mtu' of the desired nic tag.
           Parameters `mtu' and `etherstub' are mutually exclusive.
        default: null
        type: int

   [1mname[0m    Name of the nic tag.
        type: str

   state   Create or delete a SmartOS nic tag.
        choices: [absent, present]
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

[1mAUTHOR[0m: Bruce Smith (@SmithX10)

[1mEXAMPLES:[0m
- name: Create 'storage0' on '00:1b:21:a3:f5:4d'
  community.general.nictagadm:
    name: storage0
    mac: 00:1b:21:a3:f5:4d
    mtu: 9000
    state: present

- name: Remove 'storage0' nic tag
  community.general.nictagadm:
    name: storage0
    state: absent

[1mRETURN VALUES:[0m

   etherstub  Specifies if the nic tag will create and attach to an
              etherstub.
        returned: always
        sample: false
        type: bool

   force   Shows if -f was used during the deletion of a nic tag.
        returned: always
        sample: false
        type: bool

   mac     MAC Address that the nic tag was attached to.
        returned: always
        sample: 00:1b:21:a3:f5:4d
        type: str

   mtu     Specifies which MTU size was passed during the nictagadm
           add command. mtu and etherstub are mutually exclusive.
        returned: always
        sample: 1500
        type: int

   name    Nic tag name.
        returned: always
        sample: storage0
        type: str

   state   State of the target.
        returned: always
        sample: present
        type: str

