> MODULE [1mcommunity.general.pmem[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pmem.py)

  This module allows Configuring Intel Optane Persistent Memory
  modules (PMem) using `ipmctl' and `ndctl' command line tools.

[1mOPTIONS[0m (red indicates it is required):

   appdirect  Percentage of the total capacity to use in AppDirect
              Mode (`0'-`100').
              Create AppDirect capacity utilizing hardware
              interleaving across the requested PMem modules if
              applicable given the specified target.
              Total of `appdirect', `memorymode' and `reserved' must
              be `100'.
        default: null
        type: int

   appdirect_interleaved  Create AppDirect capacity that is
                          interleaved any other PMem modules.
        default: true
        type: bool

   memorymode  Percentage of the total capacity to use in Memory Mode
               (`0'-`100').
        default: null
        type: int

   namespace  This enables to set the configuration for the namespace
              of the PMem.
        default: null
        elements: dict
        type: list
        suboptions:

           [1mmode[0m  The mode of namespace. The detail of the mode is in
                 the man page of ndctl-create-namespace.
          choices: [raw, sector, fsdax, devdax]
          type: str

           size  The size of namespace. This option supports the
                 suffixes `k' or `K' or `KB' for KiB, `m' or `M' or
                 `MB' for MiB, `g' or `G' or `GB' for GiB and `t' or
                 `T' or `TB' for TiB.
                 This option is required if multiple namespaces are
                 configured.
                 If this option is not set, all of the available space
                 of a region is configured.
          default: null
          type: str

           type  The type of namespace. The detail of the type is in
                 the man page of ndctl-create-namespace.
          choices: [pmem, blk]
          default: null
          type: str

   namespace_append  Enable to append the new namespaces to the
                     system.
                     The default is `false' so the all existing
                     namespaces not listed in `namespace' are removed.
        default: false
        type: bool

   reserved  Percentage of the capacity to reserve (`0'-`100').
             `reserved' will not be mapped into the system physical
             address space and will be presented as reserved capacity
             with Show Device and Show Memory Resources Commands.
             `reserved' will be set automatically if this is not
             configured.
        default: null
        type: int

   socket  This enables to set the configuration for each socket by
           using the socket ID.
           Total of `appdirect', `memorymode' and `reserved' must be
           `100' within one socket.
        default: null
        elements: dict
        type: list
        suboptions:

           [1mappdirect[0m  Percentage of the total capacity to use in
                      AppDirect Mode (`0'-`100') within the socket ID.
          type: int

           appdirect_interleaved  Create AppDirect capacity that is
                                  interleaved any other PMem modules
                                  within the socket ID.
          default: true
          type: bool

           [1mid[0m  The socket ID of the PMem module.
          type: int

           [1mmemorymode[0m  Percentage of the total capacity to use in
                       Memory Mode (`0'-`100') within the socket ID.
          type: int

           reserved  Percentage of the capacity to reserve (`0'-`100')
                     within the socket ID.
          default: null
          type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  `ipmctl' and `ndctl' command line tools, xmltodict


[1mAUTHOR[0m: Masayoshi Mizuma (@mizumm)

[1mEXAMPLES:[0m
- name: Configure the Pmem as AppDirect 10, Memory Mode 70, and the Reserved 20 percent.
  community.general.pmem:
    appdirect: 10
    memorymode: 70

- name: Configure the Pmem as AppDirect 10, Memory Mode 80, and the Reserved 10 percent.
  community.general.pmem:
    appdirect: 10
    memorymode: 80
    reserved: 10

- name: Configure the Pmem as AppDirect with not interleaved 10, Memory Mode 70, and the Reserved 20 percent.
  community.general.pmem:
    appdirect: 10
    appdirect_interleaved: false
    memorymode: 70

- name: Configure the Pmem each socket.
  community.general.pmem:
    socket:
      - id: 0
        appdirect: 10
        appdirect_interleaved: false
        memorymode: 70
        reserved: 20
      - id: 1
        appdirect: 10
        memorymode: 80
        reserved: 10

- name: Configure the two namespaces.
  community.general.pmem:
    namespace:
      - size: 1GB
        type: pmem
        mode: raw
      - size: 320MB
        type: pmem
        mode: sector

[1mRETURN VALUES:[0m

   reboot_required  Indicates that the system reboot is required to
                    complete the PMem configuration.
        returned: success
        sample: true
        type: bool

   result  Shows the value of AppDirect, Memory Mode and Reserved size
           in bytes.
           If `socket' argument is provided, shows the values in each
           socket with `socket' which contains the socket ID.
           If `namespace' argument is provided, shows the detail of
           each namespace.
        elements: dict
        returned: success
        sample: [{appdirect: 111669149696, memorymode: 970662608896, reserved: 3626500096, socket: 0},
          {appdirect: 111669149696, memorymode: 970662608896, reserved: 3626500096, socket: 1}]
        type: list
        contains:

           appdirect  AppDirect size in bytes.
          type: int

           memorymode  Memory Mode size in bytes.
          type: int

           namespace  The list of the detail of namespace.
          type: list

           reserved  Reserved size in bytes.
          type: int

           socket  The socket ID to be configured.
          type: int

