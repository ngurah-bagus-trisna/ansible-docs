> MODULE [1mcommunity.general.ipmi_boot[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipmi_boot.py)

  Use this module to manage order of boot devices.

[1mOPTIONS[0m (red indicates it is required):

   [1mbootdev[0m  Set boot device to use on next reboot.
            The choices for the device are:
            `network' -- Request network boot.
            `floppy' -- Boot from floppy.
            `hd' -- Boot from hard drive.
            `safe' -- Boot from hard drive, requesting 'safe mode'.
            `optical' -- boot from CD/DVD/BD drive.
            `setup' -- Boot into setup utility.
            `default' -- remove any IPMI directed boot device request.
        choices: [network, floppy, hd, safe, optical, setup, default]
        type: str

   key     Encryption key to connect to the BMC in hex format.
        default: null
        type: str

   [1mname[0m    Hostname or IP address of the BMC.
        type: str

   [1mpassword[0m  Password to connect to the BMC.
        type: str

   persistent  If set, ask that system firmware uses this device
               beyond next boot. Be aware many systems do not honor
               this.
        default: false
        type: bool

   port    Remote RMCP port.
        default: 623
        type: int

   state   Whether to ensure that boot devices is desired.
           The choices for the state are: - present -- Request system
           turn on - absent -- Request system turn on.
        choices: [present, absent]
        default: present
        type: str

   uefiboot  If set, request UEFI boot explicitly. Strictly speaking,
             the spec suggests that if not set, the system should BIOS
             boot and offers no "do not care" option. In practice,
             this flag not being set does not preclude UEFI boot on
             any system I have encountered.
        default: false
        type: bool

   [1muser[0m    Username to use to connect to the BMC.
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

[1mREQUIREMENTS:[0m  pyghmi


[1mAUTHOR[0m: Bulat Gaifullin (@bgaifullin) <gaifullinbf@gmail.com>

[1mEXAMPLES:[0m
- name: Ensure bootdevice is HD
  community.general.ipmi_boot:
    name: test.testdomain.com
    user: admin
    password: password
    bootdev: hd

- name: Ensure bootdevice is not Network
  community.general.ipmi_boot:
    name: test.testdomain.com
    user: admin
    password: password
    key: 1234567890AABBCCDEFF000000EEEE12
    bootdev: network
    state: absent

[1mRETURN VALUES:[0m

   bootdev  The boot device name which will be used beyond next boot.
        returned: success
        sample: default
        type: str

   persistent  If True, system firmware will use this device beyond
               next boot.
        returned: success
        sample: false
        type: bool

   uefimode  If True, system firmware will use UEFI boot explicitly
             beyond next boot.
        returned: success
        sample: false
        type: bool

