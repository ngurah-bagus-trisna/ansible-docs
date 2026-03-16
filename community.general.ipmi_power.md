> MODULE [1mcommunity.general.ipmi_power[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipmi_power.py)

  Use this module for power management.

[1mOPTIONS[0m (red indicates it is required):

   key     Encryption key to connect to the BMC in hex format.
        default: null
        type: str

   machine  Provide a list of the remote target address for the bridge
            IPMI request, and the power status.
            Either this option or `state' is required.
        default: null
        elements: dict
        type: list
        suboptions:

           state  Whether to ensure that the machine specified by
                  `machine[].targetAddress' in desired state.
                  If this option is not set, the power state is set by
                  `state'.
                  If both this option and `state' are set, this option
                  takes precedence over `state'.
          choices: ['on', 'off', shutdown, reset, boot]
          default: null
          type: str

           [1mtargetAddress[0m  Remote target address for the bridge IPMI
                          request.
          type: int

   [1mname[0m    Hostname or IP address of the BMC.
        type: str

   [1mpassword[0m  Password to connect to the BMC.
        type: str

   port    Remote RMCP port.
        default: 623
        type: int

   state   Whether to ensure that the machine in desired state.
           The choices for state are:
           `on' -- Request system turn on.
           `off' -- Request system turn off without waiting for OS to
           shutdown.
           `shutdown' -- Have system request OS proper shutdown.
           `reset' -- Request system reset without waiting for OS.
           `boot' -- If system is off, then `on', else `reset'.
           Either this option or `machine' is required.
        choices: ['on', 'off', shutdown, reset, boot]
        default: null
        type: str

   timeout  Maximum number of seconds before interrupt request.
        default: 300
        type: int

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
- name: Ensure machine is powered on
  community.general.ipmi_power:
    name: test.testdomain.com
    user: admin
    password: password
    state: 'on'

- name: Ensure machines of which remote target address is 48 and 50 are powered off
  community.general.ipmi_power:
    name: test.testdomain.com
    user: admin
    password: password
    state: 'off'
    machine:
      - targetAddress: 48
      - targetAddress: 50

- name: Ensure machine of which remote target address is 48 is powered on, and 50 is powered off
  community.general.ipmi_power:
    name: test.testdomain.com
    user: admin
    password: password
    machine:
      - targetAddress: 48
        state: 'on'
      - targetAddress: 50
        state: 'off'

[1mRETURN VALUES:[0m

   powerstate  The current power state of the machine.
        returned: success and `machine' is not provided
        sample: 'on'
        type: str

   status  The current power state of the machine when the machine
           option is set.
        elements: dict
        returned: success and `machine' is provided
        sample: [{powerstate: 'on', targetAddress: 48}, {powerstate: 'on', targetAddress: 50}]
        type: list
        contains:

           powerstate  The current power state of the machine
                       specified by `status[].targetAddress'.
          type: str

           targetAddress  The remote target address.
          type: int

