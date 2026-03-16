> MODULE [1mcommunity.general.packet_volume[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/packet_volume.py)

  Create/delete a volume in Packet host.
  API is documented at https://www.packet.com/developers/api/#volumes.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Packet API token. You can also supply it in environment
               variable `PACKET_API_TOKEN'.
        default: null
        type: str

   billing_cycle  Billing cycle for new volume.
        choices: [hourly, monthly]
        default: hourly
        type: str

   description  User-defined description attribute for Packet volume.
                It is used used as idempotent identifier - if volume
                with given description exists, new one is not created.
        default: null
        type: str

   facility  Location of the volume.
             Volumes can only be attached to device in the same
             location.
        default: null
        type: str

   id      UUID of a volume.
        default: null
        type: str

   locked  Create new volume locked.
        default: false
        type: bool

   name    Selector for API-generated name of the volume.
        default: null
        type: str

   plan    `storage_1' for standard tier, `storage_2' for premium
           (performance) tier.
           Tiers are described at
           https://www.packet.com/cloud/storage/.
        choices: [storage_1, storage_2]
        default: storage_1
        type: str

   [1mproject_id[0m  ID of project of the device.
        type: str

   size    Size of the volume in gigabytes.
        default: null
        type: int

   snapshot_policy  Snapshot policy for new volume.
        default: null
        type: dict
        suboptions:

           [1msnapshot_count[0m  How many snapshots to keep, a positive
                           integer.
          type: int

           [1msnapshot_frequency[0m  Frequency of snapshots.
          choices: [15min, 1hour, 1day, 1week, 1month, 1year]
          type: str

   state   Desired state of the volume.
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

[1mREQUIREMENTS:[0m  packet-python >= 1.35


[1mAUTHOR[0m: Tomas Karasek (@t0mk) <tom.to.the.k@gmail.com>, Nurfet Becirevic (@nurfet-becirevic) <nurfet.becirevic@gmail.com>

[1mEXAMPLES:[0m
# All the examples assume that you have your Packet API token in env var PACKET_API_TOKEN.
# You can also pass the api token in module param auth_token.

- hosts: localhost
  vars:
    volname: testvol123
    project_id: 53000fb2-ee46-4673-93a8-de2c2bdba33b

  tasks:
    - name: Create volume
      community.general.packet_volume:
        description: "{{ volname }}"
        project_id: "{{ project_id }}"
        facility: 'ewr1'
        plan: 'storage_1'
        state: present
        size: 10
        snapshot_policy:
          snapshot_count: 10
          snapshot_frequency: 1day
      register: result_create

    - name: Delete volume
      community.general.packet_volume:
        id: "{{ result_create.id }}"
        project_id: "{{ project_id }}"
        state: absent

[1mRETURN VALUES:[0m

   description  The user-defined description of the volume resource.
        returned: success
        sample: Just another volume
        type: str

   id      UUID of specified volume.
        returned: success
        sample: 53000fb2-ee46-4673-93a8-de2c2bdba33c
        type: str

   name    The API-generated name of the volume resource.
        returned: if volume is attached/detached to/from some device
        sample: volume-a91dc506
        type: str

