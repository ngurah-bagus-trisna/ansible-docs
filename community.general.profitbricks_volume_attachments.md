> MODULE [1mcommunity.general.profitbricks_volume_attachments[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/profitbricks_volume_attachments.py)

  Allows you to attach or detach a volume from a ProfitBricks server.
  This module has a dependency on profitbricks >= 1.0.0.
[1mDEPRECATED: [0m
	Reason: Module relies on library unsupported since 2021.
	Will be removed in: community.general 11.0.0
	Alternatives: Profitbricks has rebranded as Ionos Cloud and they provide a collection named ionoscloudsdk.ionoscloud. Whilst it is likely it will provide the features of this module, that has not been verified. Please refer to that collection's documentation for more details.


[1mOPTIONS[0m (red indicates it is required):

   datacenter  The datacenter in which to operate.
        default: null
        type: str

   server  The name of the server you wish to detach or attach the
           volume.
        default: null
        type: str

   state   Indicate desired state of the resource.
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

   volume  The volume name or ID.
        default: null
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
- name: Attach a volume
  community.general.profitbricks_volume_attachments:
    datacenter: Tardis One
    server: node002
    volume: vol01
    wait_timeout: 500
    state: present

- name: Detach a volume
  community.general.profitbricks_volume_attachments:
    datacenter: Tardis One
    server: node002
    volume: vol01
    wait_timeout: 500
    state: absent

