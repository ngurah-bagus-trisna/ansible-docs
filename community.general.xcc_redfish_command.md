> MODULE [1mcommunity.general.xcc_redfish_command[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/xcc_redfish_command.py)

  Builds Redfish URIs locally and sends them to remote OOB controllers
  to perform an action or get information back or update a
  configuration attribute.
  Manages virtual media.
  Supports getting information back using GET method.
  Supports updating a configuration attribute using PATCH method.
  Supports performing an action using POST method.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Security token for authentication with OOB controller.
        default: null
        type: str

   [1mbaseuri[0m  Base URI of OOB controller.
        type: str

   [1mcategory[0m  Category to execute on OOB controller.
        type: str

   [1mcommand[0m  List of commands to execute on OOB controller.
        elements: str
        type: list

   password  Password for authentication with OOB controller.
        default: null
        type: str

   request_body  The request body to patch or post.
        default: null
        type: dict

   resource_id  The ID of the System, Manager or Chassis to modify.
        default: null
        type: str

   resource_uri  The resource URI to get or patch or post.
        default: null
        type: str

   timeout  Timeout in seconds for URL requests to OOB controller.
        default: 10
        type: int

   username  Username for authentication with OOB controller.
        default: null
        type: str

   virtual_media  The options for VirtualMedia commands.
        default: null
        type: dict
        suboptions:

           image_url  The URL of the image to insert or eject.
          default: null
          type: str

           inserted  Indicates if the image is treated as inserted on
                     command completion.
          default: true
          type: bool

           media_types  The list of media types appropriate for the
                        image.
          default: []
          elements: str
          type: list

           password  The password for accessing the image URL.
          default: null
          type: str

           transfer_method  The transfer method to use with the image.
          default: null
          type: str

           transfer_protocol_type  The network protocol to use with
                                   the image.
          default: null
          type: str

           username  The username for accessing the image URL.
          default: null
          type: str

           write_protected  Indicates if the media is treated as
                            write-protected.
          default: true
          type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Yuyan Pan (@panyy3)

[1mEXAMPLES:[0m
- name: Insert Virtual Media
  community.general.xcc_redfish_command:
    category: Manager
    command: VirtualMediaInsert
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    virtual_media:
      image_url: "http://example.com/images/SomeLinux-current.iso"
      media_types:
        - CD
        - DVD
    resource_id: "1"

- name: Eject Virtual Media
  community.general.xcc_redfish_command:
    category: Manager
    command: VirtualMediaEject
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    virtual_media:
      image_url: "http://example.com/images/SomeLinux-current.iso"
    resource_id: "1"

- name: Eject all Virtual Media
  community.general.xcc_redfish_command:
    category: Manager
    command: VirtualMediaEject
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    resource_id: "1"

- name: Get ComputeSystem Oem property SystemStatus via GetResource command
  community.general.xcc_redfish_command:
    category: Raw
    command: GetResource
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    resource_uri: "/redfish/v1/Systems/1"
  register: result
- ansible.builtin.debug:
    msg: "{{ result.redfish_facts.data.Oem.Lenovo.SystemStatus }}"

- name: Get Oem DNS setting via GetResource command
  community.general.xcc_redfish_command:
    category: Raw
    command: GetResource
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    resource_uri: "/redfish/v1/Managers/1/NetworkProtocol/Oem/Lenovo/DNS"
  register: result

- name: Print fetched information
  ansible.builtin.debug:
    msg: "{{ result.redfish_facts.data }}"

- name: Get Lenovo FoD key collection resource via GetCollectionResource command
  community.general.xcc_redfish_command:
    category: Raw
    command: GetCollectionResource
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    resource_uri: "/redfish/v1/Managers/1/Oem/Lenovo/FoD/Keys"
  register: result

- name: Print fetched information
  ansible.builtin.debug:
    msg: "{{ result.redfish_facts.data_list }}"

- name: Update ComputeSystem property AssetTag via PatchResource command
  community.general.xcc_redfish_command:
    category: Raw
    command: PatchResource
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    resource_uri: "/redfish/v1/Systems/1"
    request_body:
      AssetTag: "new_asset_tag"

- name: Perform BootToBIOSSetup action via PostResource command
  community.general.xcc_redfish_command:
    category: Raw
    command: PostResource
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    resource_uri: "/redfish/v1/Systems/1/Actions/Oem/LenovoComputerSystem.BootToBIOSSetup"
    request_body: {}

- name: Perform SecureBoot.ResetKeys action via PostResource command
  community.general.xcc_redfish_command:
    category: Raw
    command: PostResource
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    resource_uri: "/redfish/v1/Systems/1/SecureBoot/Actions/SecureBoot.ResetKeys"
    request_body:
      ResetKeysType: DeleteAllKeys

- name: Create session
  community.general.redfish_command:
    category: Sessions
    command: CreateSession
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
  register: result

- name: Update Manager DateTimeLocalOffset property using security token for auth
  community.general.xcc_redfish_command:
    category: Raw
    command: PatchResource
    baseuri: "{{ baseuri }}"
    auth_token: "{{ result.session.token }}"
    resource_uri: "/redfish/v1/Managers/1"
    request_body:
      DateTimeLocalOffset: "+08:00"

- name: Delete session using security token created by CreateSesssion above
  community.general.redfish_command:
    category: Sessions
    command: DeleteSession
    baseuri: "{{ baseuri }}"
    auth_token: "{{ result.session.token }}"
    session_uri: "{{ result.session.uri }}"

[1mRETURN VALUES:[0m

   msg     A message related to the performed action(s).
        returned: when failure or action/update success
        sample: Action was successful
        type: str

   redfish_facts  Resource content.
        returned: when command == GetResource or command == GetCollectionResource
        sample: '{ "redfish_facts": { "data": { "@odata.etag": "\"3179bf00d69f25a8b3c\"",
          "@odata.id": "/redfish/v1/Managers/1/NetworkProtocol/Oem/Lenovo/DNS", "@odata.type":
          "#LenovoDNS.v1_0_0.LenovoDNS", "DDNS": [ { "DDNSEnable": true, "DomainName": "",
          "DomainNameSource": "DHCP" } ], "DNSEnable": true, "Description": "This resource
          is used to represent a DNS resource for a Redfish implementation.", "IPv4Address1":
          "10.103.62.178", "IPv4Address2": "0.0.0.0", "IPv4Address3": "0.0.0.0", "IPv6Address1":
          "::", "IPv6Address2": "::", "IPv6Address3": "::", "Id": "LenovoDNS", "PreferredAddresstype":
          "IPv4" }, "ret": true } }'
        type: dict

