> MODULE [1mcommunity.general.profitbricks_nic[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/profitbricks_nic.py)

  This module allows you to create or restore a volume snapshot. This
  module has a dependency on profitbricks >= 1.0.0.
[1mDEPRECATED: [0m
	Reason: Module relies on library unsupported since 2021.
	Will be removed in: community.general 11.0.0
	Alternatives: Profitbricks has rebranded as Ionos Cloud and they provide a collection named ionoscloudsdk.ionoscloud. Whilst it is likely it will provide the features of this module, that has not been verified. Please refer to that collection's documentation for more details.


[1mOPTIONS[0m (red indicates it is required):

   [1mdatacenter[0m  The datacenter in which to operate.
        type: str

   lan     The LAN to place the NIC on. You can pass a LAN that does
           not exist and it will be created. Required on create.
        default: null
        type: str

   name    The name or ID of the NIC. This is only required on
           deletes, but not on create.
           If not specified, it defaults to a value based on UUID4.
        default: null
        type: str

   [1mserver[0m  The server name or ID.
        type: str

   state   Indicate desired state of the resource.
           The available choices are: `present', `absent'.
        default: present
        type: str

   [1msubscription_password[0m  THe ProfitBricks password. Overrides the
                          `PB_PASSWORD' environment variable.
        type: str

   [1msubscription_user[0m  The ProfitBricks username. Overrides the
                      `PB_SUBSCRIPTION_ID' environment variable.
        type: str

   wait    Wait for the operation to complete before returning.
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
- name: Create a NIC
  community.general.profitbricks_nic:
    datacenter: Tardis One
    server: node002
    lan: 2
    wait_timeout: 500
    state: present

- name: Remove a NIC
  community.general.profitbricks_nic:
    datacenter: Tardis One
    server: node002
    name: 7341c2454f
    wait_timeout: 500
    state: absent

