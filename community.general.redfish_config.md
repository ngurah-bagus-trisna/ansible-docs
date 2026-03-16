> MODULE [1mcommunity.general.redfish_config[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/redfish_config.py)

  Builds Redfish URIs locally and sends them to remote OOB controllers
  to set or update a configuration attribute.
  Manages BIOS configuration settings.
  Manages OOB controller configuration settings.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Security token for authenticating to OOB controller.
        default: null
        type: str

   [1mbaseuri[0m  Base URI of OOB controller.
        type: str

   bios_attributes  Dictionary of BIOS attributes to update.
        default: {}
        type: dict

   boot_order  List of BootOptionReference strings specifying the
               BootOrder.
        default: []
        elements: str
        type: list

   [1mcategory[0m  Category to execute on OOB controller.
        type: str

   ciphers  SSL/TLS Ciphers to use for the request.
            When a list is provided, all ciphers are joined in order
            with `:'.
            See the OpenSSL Cipher List Format
            <https://www.openssl.org/docs/manmaster/man1/openssl-ciphers.html#CIPHER-LIST-FORMAT>
            for more details.
            The available ciphers is dependent on the Python and
            OpenSSL/LibreSSL versions.
        default: null
        elements: str
        type: list

   [1mcommand[0m  List of commands to execute on OOB controller.
        elements: str
        type: list

   hostinterface_config  Setting dict of HostInterface on OOB
                         controller.
        default: {}
        type: dict

   hostinterface_id  Redfish HostInterface instance ID if multiple
                     HostInterfaces are present.
        default: null
        type: str

   network_protocols  Setting dict of manager services to update.
        default: {}
        type: dict

   nic_addr  EthernetInterface Address string on OOB controller.
        default: 'null'
        type: str

   nic_config  Setting dict of EthernetInterface on OOB controller.
        default: {}
        type: dict

   password  Password for authenticating to OOB controller.
        default: null
        type: str

   resource_id  ID of the System, Manager or Chassis to modify.
        default: null
        type: str

   secure_boot_enable  Setting parameter to enable or disable
                       SecureBoot.
        default: true
        type: bool

   service_id  ID of the manager to update.
        default: null
        type: str

   sessions_config  Setting dict of Sessions.
        default: {}
        type: dict

   storage_none_volume_deletion  Indicates if all non-RAID volumes are
                                 automatically deleted prior to
                                 creating the new volume.
        default: false
        type: bool

   storage_subsystem_id  ID of the Storage Subsystem on which the
                         volume is to be created.
        default: ''
        type: str

   strip_etag_quotes  Removes surrounding quotes of etag used in
                      `If-Match' header of `PATCH' requests.
                      Only use this option to resolve bad vendor
                      implementation where `If-Match' only matches the
                      unquoted etag string.
        default: false
        type: bool

   timeout  Timeout in seconds for HTTP requests to OOB controller.
            The default value for this parameter changed from `10' to
            `60' in community.general 9.0.0.
        default: 60
        type: int

   username  Username for authenticating to OOB controller.
        default: null
        type: str

   volume_details  Setting dict of volume to be created.
                   If `CapacityBytes' key is not specified in this
                   dictionary, the size of the volume will be
                   determined by the Redfish service. It is possible
                   the size will not be the maximum available size.
        default: {}
        type: dict

   volume_ids  List of IDs of volumes to be deleted.
        default: []
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Jose Delarosa (@jose-delarosa), T S Kushal (@TSKushal)

[1mEXAMPLES:[0m
- name: Set BootMode to UEFI
  community.general.redfish_config:
    category: Systems
    command: SetBiosAttributes
    resource_id: 437XR1138R2
    bios_attributes:
      BootMode: "Uefi"
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set multiple BootMode attributes
  community.general.redfish_config:
    category: Systems
    command: SetBiosAttributes
    resource_id: 437XR1138R2
    bios_attributes:
      BootMode: "Bios"
      OneTimeBootMode: "Enabled"
      BootSeqRetry: "Enabled"
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Enable PXE Boot for NIC1
  community.general.redfish_config:
    category: Systems
    command: SetBiosAttributes
    resource_id: 437XR1138R2
    bios_attributes:
      PxeDev1EnDis: Enabled
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set BIOS default settings with a timeout of 20 seconds
  community.general.redfish_config:
    category: Systems
    command: SetBiosDefaultSettings
    resource_id: 437XR1138R2
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    timeout: 20

- name: Set boot order
  community.general.redfish_config:
    category: Systems
    command: SetBootOrder
    boot_order:
      - Boot0002
      - Boot0001
      - Boot0000
      - Boot0003
      - Boot0004
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set boot order to the default
  community.general.redfish_config:
    category: Systems
    command: SetDefaultBootOrder
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set Manager Network Protocols
  community.general.redfish_config:
    category: Manager
    command: SetNetworkProtocols
    network_protocols:
      SNMP:
        ProtocolEnabled: true
        Port: 161
      HTTP:
        ProtocolEnabled: false
        Port: 8080
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set Manager NIC
  community.general.redfish_config:
    category: Manager
    command: SetManagerNic
    nic_config:
      DHCPv4:
        DHCPEnabled: false
      IPv4StaticAddresses:
        Address: 192.168.1.3
        Gateway: 192.168.1.1
        SubnetMask: 255.255.255.0
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Disable Host Interface
  community.general.redfish_config:
    category: Manager
    command: SetHostInterface
    hostinterface_config:
      InterfaceEnabled: false
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Enable Host Interface for HostInterface resource ID '2'
  community.general.redfish_config:
    category: Manager
    command: SetHostInterface
    hostinterface_config:
      InterfaceEnabled: true
    hostinterface_id: "2"
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set SessionService Session Timeout to 30 minutes
  community.general.redfish_config:
    category: Sessions
    command: SetSessionService
    sessions_config:
      SessionTimeout: 1800
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Enable SecureBoot
  community.general.redfish_config:
    category: Systems
    command: EnableSecureBoot
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set SecureBoot
  community.general.redfish_config:
    category: Systems
    command: SetSecureBoot
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    secure_boot_enable: true

- name: Delete All Volumes
  community.general.redfish_config:
    category: Systems
    command: DeleteVolumes
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    storage_subsystem_id: "DExxxxxx"
    volume_ids: ["volume1", "volume2"]

- name: Create Volume
  community.general.redfish_config:
    category: Systems
    command: CreateVolume
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    storage_subsystem_id: "DExxxxxx"
    volume_details:
      Name: "MR Volume"
      RAIDType: "RAID0"
      Drives:
        - "/redfish/v1/Systems/1/Storage/DE00B000/Drives/1"

- name: Set service identification to {{ service_id }}
  community.general.redfish_config:
    category: Manager
    command: SetServiceIdentification
    service_id: "{{ service_id }}"
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

[1mRETURN VALUES:[0m

   msg     Message with action result or error description.
        returned: always
        sample: Action was successful
        type: str

