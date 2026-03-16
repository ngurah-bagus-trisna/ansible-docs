> MODULE [1mcommunity.general.profitbricks_datacenter[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/profitbricks_datacenter.py)

  This is a simple module that supports creating or removing vDCs. A
  vDC is required before you can create servers. This module has a
  dependency on profitbricks >= 1.0.0.
[1mDEPRECATED: [0m
	Reason: Module relies on library unsupported since 2021.
	Will be removed in: community.general 11.0.0
	Alternatives: Profitbricks has rebranded as Ionos Cloud and they provide a collection named ionoscloudsdk.ionoscloud. Whilst it is likely it will provide the features of this module, that has not been verified. Please refer to that collection's documentation for more details.


[1mOPTIONS[0m (red indicates it is required):

   description  The description of the virtual datacenter.
        default: null
        type: str

   location  The datacenter location.
        choices: [us/las, de/fra, de/fkb]
        default: us/las
        type: str

   name    The name of the virtual datacenter.
        default: null
        type: str

   state   Create or terminate datacenters.
           The available choices are: `present', `absent'.
        default: present
        type: str

   subscription_password  THe ProfitBricks password. Overrides the
                          `PB_PASSWORD' environment variable.
        default: null
        type: str

   subscription_user  The ProfitBricks username. Overrides the
                      `PB_SUBSCRIPTION_ID' environment variable.
        default: null
        type: str

   wait    Wait for the datacenter to be created before returning.
        default: true
        type: bool

   wait_timeout  How long before wait gives up, in seconds.
        default: 600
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

[1mREQUIREMENTS:[0m  profitbricks


[1mAUTHOR[0m: Matt Baldwin (@baldwinSPC) <baldwin@stackpointcloud.com>

[1mEXAMPLES:[0m
- name: Create a datacenter
  community.general.profitbricks_datacenter:
    datacenter: Tardis One
    wait_timeout: 500

- name: Destroy a datacenter (remove all servers, volumes, and other objects in the datacenter)
  community.general.profitbricks_datacenter:
    datacenter: Tardis One
    wait_timeout: 500
    state: absent

