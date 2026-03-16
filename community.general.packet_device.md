> MODULE [1mcommunity.general.packet_device[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/packet_device.py)

  Manage a bare metal server in the Packet Host (a "device" in the API
  terms).
  When the machine is created it can optionally wait for public IP
  address, or for active state.
  This module has a dependency on packet >= 1.0.
  API is documented at https://www.packet.net/developers/api/devices.

[1mOPTIONS[0m (red indicates it is required):

   always_pxe  Persist PXE as the first boot option.
               Normally, the PXE process happens only on the first
               boot. Set this arg to have your device continuously
               boot to iPXE.
        default: false
        type: bool

   auth_token  Packet API token. You can also supply it in environment
               variable `PACKET_API_TOKEN'.
        default: null
        type: str

   count   The number of devices to create. Count number can be
           included in hostname using the `%d' string formatter.
        default: 1
        type: int

   count_offset  From which number to start the count.
        default: 1
        type: int

   device_ids  List of device IDs on which to operate.
        default: null
        elements: str
        type: list

   facility  Facility slug for device creation. See Packet API for
             current list -
             https://www.packet.net/developers/api/facilities/.
        default: null
        type: str

   features  Dict with "features" for device creation. See Packet API
             docs for details.
        default: null
        type: dict

   hostnames  A hostname of a device, or a list of hostnames.
              If given string or one-item list, you can use the `"%d"'
              Python string format to expand numbers from `count'.
              If only one hostname, it might be expanded to list if
              `count'>1.
        aliases: [name]
        default: null
        elements: str
        type: list

   ipxe_script_url  URL of custom iPXE script for provisioning.
                    More about custom iPXE for Packet devices at
                    https://help.packet.net/technical/infrastructure/custom-ipxe.
        default: ''
        type: str

   locked  Whether to lock a created device.
        aliases: [lock]
        default: false
        type: bool

   operating_system  OS slug for device creation. See Packet API for
                     current list -
                     https://www.packet.net/developers/api/operatingsystems/.
        default: null
        type: str

   plan    Plan slug for device creation. See Packet API for current
           list - https://www.packet.net/developers/api/plans/.
        default: null
        type: str

   [1mproject_id[0m  ID of project of the device.
        type: str

   state   Desired state of the device.
           If set to `present' (the default), the module call will
           return immediately after the device-creating HTTP request
           successfully returns.
           If set to `active', the module call will block until all
           the specified devices are in state active due to the Packet
           API, or until `wait_timeout'.
        choices: [present, absent, active, inactive, rebooted]
        default: present
        type: str

   tags    List of device tags.
           Currently implemented only for device creation.
        default: null
        elements: str
        type: list

   user_data  Userdata blob made available to the machine.
        default: null
        type: str

   wait_for_public_IPv  Whether to wait for the instance to be
                        assigned a public IPv4/IPv6 address.
                        If set to 4, it will wait until IPv4 is
                        assigned to the instance.
                        If set to 6, wait until public IPv6 is
                        assigned to the instance.
        choices: [4, 6]
        default: null
        type: int

   wait_timeout  How long (seconds) to wait either for automatic IP
                 address assignment, or for the device to reach the
                 `active' state.
                 If `wait_for_public_IPv' is set and `state=active',
                 the module will wait for both events consequently,
                 applying the timeout twice.
        default: 900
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

[1mREQUIREMENTS:[0m  packet-python >= 1.35


[1mAUTHOR[0m: Tomas Karasek (@t0mk) <tom.to.the.k@gmail.com>, Matt Baldwin (@baldwinSPC) <baldwin@stackpointcloud.com>, Thibaud Morel l'Horset (@teebes) <teebes@gmail.com>

[1mEXAMPLES:[0m
# All the examples assume that you have your Packet API token in environment variable PACKET_API_TOKEN.
# You can also pass it to the auth_token parameter of the module instead.

# Creating devices

- name: Create 1 device
  hosts: localhost
  tasks:
    - community.general.packet_device:
        project_id: 89b497ee-5afc-420a-8fb5-56984898f4df
        hostnames: myserver
        tags: ci-xyz
        operating_system: ubuntu_16_04
        plan: baremetal_0
        facility: sjc1

# Create the same device and wait until it is in state "active", (when it is
# ready for other API operations). Fail if the device is not "active" in
# 10 minutes.

- name: Create device and wait up to 10 minutes for active state
  hosts: localhost
  tasks:
    - community.general.packet_device:
        project_id: 89b497ee-5afc-420a-8fb5-56984898f4df
        hostnames: myserver
        operating_system: ubuntu_16_04
        plan: baremetal_0
        facility: sjc1
        state: active
        wait_timeout: 600

- name: Create 3 ubuntu devices called server-01, server-02 and server-03
  hosts: localhost
  tasks:
    - community.general.packet_device:
        project_id: 89b497ee-5afc-420a-8fb5-56984898f4df
        hostnames: server-%02d
        count: 3
        operating_system: ubuntu_16_04
        plan: baremetal_0
        facility: sjc1

- name: Create 3 coreos devices with userdata, wait until they get IPs and then wait for SSH
  hosts: localhost
  tasks:
    - name: Create 3 devices and register their facts
      community.general.packet_device:
        hostnames: [coreos-one, coreos-two, coreos-three]
        operating_system: coreos_stable
        plan: baremetal_0
        facility: ewr1
        locked: true
        project_id: 89b497ee-5afc-420a-8fb5-56984898f4df
        wait_for_public_IPv: 4
        user_data: |
          #cloud-config
          ssh_authorized_keys:
            - {{ lookup('file', 'my_packet_sshkey') }}
          coreos:
            etcd:
              discovery: https://discovery.etcd.io/6a28e078895c5ec737174db2419bb2f3
              addr: $private_ipv4:4001
              peer-addr: $private_ipv4:7001
            fleet:
              public-ip: $private_ipv4
            units:
              - name: etcd.service
                command: start
              - name: fleet.service
                command: start
      register: newhosts

    - name: Wait for ssh
      ansible.builtin.wait_for:
        delay: 1
        host: "{{ item.public_ipv4 }}"
        port: 22
        state: started
        timeout: 500
      with_items: "{{ newhosts.devices }}"


# Other states of devices

- name: Remove 3 devices by uuid
  hosts: localhost
  tasks:
    - community.general.packet_device:
        project_id: 89b497ee-5afc-420a-8fb5-56984898f4df
        state: absent
        device_ids:
          - 1fb4faf8-a638-4ac7-8f47-86fe514c30d8
          - 2eb4faf8-a638-4ac7-8f47-86fe514c3043
          - 6bb4faf8-a638-4ac7-8f47-86fe514c301f

[1mRETURN VALUES:[0m

   changed  True if a device was altered in any way (created, modified
            or removed).
        returned: success
        sample: true
        type: bool

   devices  Information about each device that was processed.
        returned: success
        sample: [{hostname: my-server.com, id: 2a5122b9-c323-4d5c-b53c-9ad3f54273e7, locked: false,
            private-ipv4: 10.0.15.12, public_ipv4: 147.229.15.12, public_ipv6: '2604:1380:2:5200::3',
            state: provisioning, tags: []}]
        type: list

