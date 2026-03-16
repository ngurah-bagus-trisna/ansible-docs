> MODULE [1mcommunity.general.packet_volume_attachment[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/packet_volume_attachment.py)

  Attach/detach a volume to a device in the Packet host.
  API is documented at https://www.packet.com/developers/api/volumes/.
  This module creates the attachment route in the Packet API. In order
  to discover the block devices on the server, you have to run the
  Attach Scripts, as documented at
  https://help.packet.net/technical/storage/packet-block-storage-linux.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Packet API token. You can also supply it in environment
               variable `PACKET_API_TOKEN'.
        default: null
        type: str

   device  Selector for the device.
           It can be a UUID of the device, or a hostname.
           Example values: 98a14f7a-3d27-4478-b7cf-35b5670523f3, "my
           device".
        default: null
        type: str

   [1mproject_id[0m  UUID of the project to which the device and volume
               belong.
        type: str

   state   Indicate desired state of the attachment.
        choices: [present, absent]
        default: present
        type: str

   [1mvolume[0m  Selector for the volume.
           It can be a UUID, an API-generated volume name, or
           user-defined description string.
           Example values: `4a347482-b546-4f67-8300-fb5018ef0c5',
           `volume-4a347482', `my volume'.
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
    volname: testvol
    devname: testdev
    project_id: 52000fb2-ee46-4673-93a8-de2c2bdba33b

  tasks:
    - name: Create volume
      packet_volume:
        description: "{{ volname }}"
        project_id: "{{ project_id }}"
        facility: ewr1
        plan: storage_1
        state: present
        size: 10
        snapshot_policy:
          snapshot_count: 10
          snapshot_frequency: 1day

    - name: Create a device
      packet_device:
        project_id: "{{ project_id }}"
        hostnames: "{{ devname }}"
        operating_system: ubuntu_16_04
        plan: baremetal_0
        facility: ewr1
        state: present

    - name: Attach testvol to testdev
      community.general.packet_volume_attachment:
        project_id: "{{ project_id }}"
        volume: "{{ volname }}"
        device: "{{ devname }}"

    - name: Detach testvol from testdev
      community.general.packet_volume_attachment:
        project_id: "{{ project_id }}"
        volume: "{{ volname }}"
        device: "{{ devname }}"
        state: absent

[1mRETURN VALUES:[0m

   device_id  UUID of device addressed by the module call.
        returned: success
        type: str

   volume_id  UUID of volume addressed by the module call.
        returned: success
        type: str

