> MODULE [1mcommunity.general.redfish_command[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/redfish_command.py)

  Builds Redfish URIs locally and sends them to remote OOB controllers
  to perform an action.
  Manages OOB controller ex. reboot, log management.
  Manages OOB controller users ex. add, remove, update.
  Manages system power ex. on, off, graceful and forced reboot.

[1mOPTIONS[0m (red indicates it is required):

   account_properties  Properties of account service to update.
        default: {}
        type: dict

   account_types  Array of account types to apply to a user account.
        aliases: [account_accounttypes]
        default: null
        elements: str
        type: list

   auth_token  Security token for authenticating to OOB controller.
        default: null
        type: str

   [1mbaseuri[0m  Base URI of OOB controller.
        type: str

   bios_attributes  BIOS attributes that needs to be verified in the
                    given server.
        default: null
        type: dict

   boot_next  BootNext target when bootdevice is "UefiBootNext".
        default: null
        type: str

   boot_override_mode  Boot mode when using an override.
        choices: [Legacy, UEFI]
        default: null
        type: str

   bootdevice  Boot device when setting boot configuration.
        default: null
        type: str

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

   id      ID of account to delete/modify.
           Can also be used in account creation to work around vendor
           issues where the ID of the new user is required in the POST
           request.
        aliases: [account_id]
        default: null
        type: str

   new_password  New password of account to add/modify.
        aliases: [account_password]
        default: null
        type: str

   new_username  Username of account to add/delete/modify.
        aliases: [account_username]
        default: null
        type: str

   oem_account_types  Array of OEM account types to apply to a user
                      account.
        aliases: [account_oemaccounttypes]
        default: null
        elements: str
        type: list

   password  Password for authenticating to OOB controller.
        default: null
        type: str

   reset_to_defaults_mode  Mode to apply when reseting to default.
        choices: [ResetAll, PreserveNetworkAndUsers, PreserveNetwork]
        default: null
        type: str

   resource_id  ID of the System, Manager or Chassis to modify.
        default: null
        type: str

   roleid  Role of account to add/modify.
        aliases: [account_roleid]
        default: null
        type: str

   session_uri  URI of the session resource.
        default: null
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

   uefi_target  UEFI boot target when bootdevice is "UefiTarget".
        default: null
        type: str

   update_apply_time  Time when to apply the update.
        choices: [Immediate, OnReset, AtMaintenanceWindowStart, InMaintenanceWindowOnReset, OnStartUpdateRequest]
        default: null
        type: str

   update_creds  Credentials for retrieving the update image.
        default: null
        type: dict
        suboptions:

           password  Password for retrieving the update image.
          default: null
          type: str

           username  Username for retrieving the update image.
          default: null
          type: str

   update_custom_oem_header  Optional OEM header, sent as separate
                             form-data for the Multipart HTTP push
                             update.
                             The header shall start with "Oem"
                             according to DMTF Redfish spec 12.6.2.2.
                             For more details, see
                             https://www.dmtf.org/sites/default/files/standards/documents/DSP0266_1.21.0.html.
                             If set, then `update_custom_oem_params'
                             is required too.
        default: null
        type: str

   update_custom_oem_mime_type  MIME Type for custom OEM properties
                                for HTTP Multipart Push updates.
        default: null
        type: str

   update_custom_oem_params  Custom OEM properties for HTTP Multipart
                             Push updates.
                             If set, then `update_custom_oem_header'
                             is required too.
                             The properties will be passed raw without
                             any validation or conversion by Ansible.
                             This means the content can be a file, a
                             string, or any other data. If the content
                             is a dict that should be converted to
                             JSON, then the content must be converted
                             to JSON before passing it to this module
                             using the [ansible.builtin.to_json]
                             filter.
        default: null
        type: raw

   update_handle  Handle to check the status of an update in progress.
        default: null
        type: str

   update_image_file  Filename, with optional path, of the image for
                      the update.
        default: null
        type: path

   update_image_uri  URI of the image for the update.
        default: null
        type: str

   update_oem_params  Properties for HTTP Multipart Push Updates.
        default: null
        type: dict

   update_protocol  Protocol for the update.
        default: null
        type: str

   update_targets  List of target resource URIs to apply the update
                   to.
        default: []
        elements: str
        type: list

   update_username  New user name for updating account_username.
        aliases: [account_updatename]
        default: null
        type: str

   username  Username for authenticating to OOB controller.
        default: null
        type: str

   virtual_media  Options for VirtualMedia commands.
        default: null
        type: dict
        suboptions:

           image_url  URL of the image to insert or eject.
          default: null
          type: str

           inserted  Indicates that the image is treated as inserted
                     on command completion.
          default: true
          type: bool

           media_types  List of media types appropriate for the image.
          default: []
          elements: str
          type: list

           password  Password for accessing the image URL.
          default: null
          type: str

           transfer_method  Transfer method to use with the image.
          default: null
          type: str

           transfer_protocol_type  Network protocol to use with the
                                   image.
          default: null
          type: str

           username  Username for accessing the image URL.
          default: null
          type: str

           write_protected  Indicates that the media is treated as
                            write-protected.
          default: true
          type: bool

   wait    Block until the service is ready again.
        default: false
        type: bool

   wait_timeout  How long to block until the service is ready again
                 before giving up.
        default: 120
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

[1mAUTHOR[0m: Jose Delarosa (@jose-delarosa), T S Kushal (@TSKushal)

[1mEXAMPLES:[0m
- name: Restart system power gracefully
  community.general.redfish_command:
    category: Systems
    command: PowerGracefulRestart
    resource_id: 437XR1138R2
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Turn system power off
  community.general.redfish_command:
    category: Systems
    command: PowerForceOff
    resource_id: 437XR1138R2

- name: Restart system power forcefully
  community.general.redfish_command:
    category: Systems
    command: PowerForceRestart
    resource_id: 437XR1138R2

- name: Shutdown system power gracefully
  community.general.redfish_command:
    category: Systems
    command: PowerGracefulShutdown
    resource_id: 437XR1138R2

- name: Turn system power on
  community.general.redfish_command:
    category: Systems
    command: PowerOn
    resource_id: 437XR1138R2

- name: Reboot system power
  community.general.redfish_command:
    category: Systems
    command: PowerReboot
    resource_id: 437XR1138R2

- name: Set one-time boot device to {{ bootdevice }}
  community.general.redfish_command:
    category: Systems
    command: SetOneTimeBoot
    resource_id: 437XR1138R2
    bootdevice: "{{ bootdevice }}"
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set one-time boot device to UefiTarget of "/0x31/0x33/0x01/0x01"
  community.general.redfish_command:
    category: Systems
    command: SetOneTimeBoot
    resource_id: 437XR1138R2
    bootdevice: "UefiTarget"
    uefi_target: "/0x31/0x33/0x01/0x01"
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set one-time boot device to BootNext target of "Boot0001"
  community.general.redfish_command:
    category: Systems
    command: SetOneTimeBoot
    resource_id: 437XR1138R2
    bootdevice: "UefiBootNext"
    boot_next: "Boot0001"
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set persistent boot device override
  community.general.redfish_command:
    category: Systems
    command: EnableContinuousBootOverride
    resource_id: 437XR1138R2
    bootdevice: "{{ bootdevice }}"
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set one-time boot to BiosSetup
  community.general.redfish_command:
    category: Systems
    command: SetOneTimeBoot
    boot_next: BiosSetup
    boot_override_mode: Legacy
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Disable persistent boot device override
  community.general.redfish_command:
    category: Systems
    command: DisableBootOverride

- name: Set system indicator LED to blink using security token for auth
  community.general.redfish_command:
    category: Systems
    command: IndicatorLedBlink
    resource_id: 437XR1138R2
    baseuri: "{{ baseuri }}"
    auth_token: "{{ result.session.token }}"

- name: Add user
  community.general.redfish_command:
    category: Accounts
    command: AddUser
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    new_username: "{{ new_username }}"
    new_password: "{{ new_password }}"
    roleid: "{{ roleid }}"

- name: Add user with specified account types
  community.general.redfish_command:
    category: Accounts
    command: AddUser
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    new_username: "{{ new_username }}"
    new_password: "{{ new_password }}"
    roleid: "{{ roleid }}"
    account_types:
      - Redfish
      - WebUI

- name: Add user using new option aliases
  community.general.redfish_command:
    category: Accounts
    command: AddUser
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_username: "{{ account_username }}"
    account_password: "{{ account_password }}"
    account_roleid: "{{ account_roleid }}"

- name: Delete user
  community.general.redfish_command:
    category: Accounts
    command: DeleteUser
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_username: "{{ account_username }}"

- name: Disable user
  community.general.redfish_command:
    category: Accounts
    command: DisableUser
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_username: "{{ account_username }}"

- name: Enable user
  community.general.redfish_command:
    category: Accounts
    command: EnableUser
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_username: "{{ account_username }}"

- name: Add and enable user
  community.general.redfish_command:
    category: Accounts
    command: AddUser,EnableUser
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    new_username: "{{ new_username }}"
    new_password: "{{ new_password }}"
    roleid: "{{ roleid }}"

- name: Update user password
  community.general.redfish_command:
    category: Accounts
    command: UpdateUserPassword
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_username: "{{ account_username }}"
    account_password: "{{ account_password }}"

- name: Update user role
  community.general.redfish_command:
    category: Accounts
    command: UpdateUserRole
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_username: "{{ account_username }}"
    roleid: "{{ roleid }}"

- name: Update user name
  community.general.redfish_command:
    category: Accounts
    command: UpdateUserName
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_username: "{{ account_username }}"
    account_updatename: "{{ account_updatename }}"

- name: Update user name
  community.general.redfish_command:
    category: Accounts
    command: UpdateUserName
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_username: "{{ account_username }}"
    update_username: "{{ update_username }}"

- name: Update AccountService properties
  community.general.redfish_command:
    category: Accounts
    command: UpdateAccountServiceProperties
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_properties:
      AccountLockoutThreshold: 5
      AccountLockoutDuration: 600

- name: Update user AccountTypes
  community.general.redfish_command:
    category: Accounts
    command: UpdateUserAccountTypes
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    account_username: "{{ account_username }}"
    account_types:
      - Redfish
      - WebUI

- name: Clear Manager Logs with a timeout of 20 seconds
  community.general.redfish_command:
    category: Manager
    command: ClearLogs
    resource_id: BMC
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    timeout: 20

- name: Create session
  community.general.redfish_command:
    category: Sessions
    command: CreateSession
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
  register: result

- name: Set chassis indicator LED to blink using security token for auth
  community.general.redfish_command:
    category: Chassis
    command: IndicatorLedBlink
    resource_id: 1U
    baseuri: "{{ baseuri }}"
    auth_token: "{{ result.session.token }}"

- name: Delete session using security token created by CreateSesssion above
  community.general.redfish_command:
    category: Sessions
    command: DeleteSession
    baseuri: "{{ baseuri }}"
    auth_token: "{{ result.session.token }}"
    session_uri: "{{ result.session.uri }}"

- name: Clear Sessions
  community.general.redfish_command:
    category: Sessions
    command: ClearSessions
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Simple update
  community.general.redfish_command:
    category: Update
    command: SimpleUpdate
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    update_image_uri: https://example.com/myupdate.img

- name: Simple update with additional options
  community.general.redfish_command:
    category: Update
    command: SimpleUpdate
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    update_image_uri: //example.com/myupdate.img
    update_protocol: FTP
    update_targets:
      - /redfish/v1/UpdateService/FirmwareInventory/BMC
    update_creds:
      username: operator
      password: supersecretpwd

- name: Multipart HTTP push update; timeout is 600 seconds to allow for a large image transfer
  community.general.redfish_command:
    category: Update
    command: MultipartHTTPPushUpdate
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    timeout: 600
    update_image_file: ~/images/myupdate.img

- name: Multipart HTTP push with additional options; timeout is 600 seconds to allow for a large image transfer
  community.general.redfish_command:
    category: Update
    command: MultipartHTTPPushUpdate
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    timeout: 600
    update_image_file: ~/images/myupdate.img
    update_targets:
      - /redfish/v1/UpdateService/FirmwareInventory/BMC
    update_oem_params:
      PreserveConfiguration: false

- name: Multipart HTTP push with custom OEM options
  vars:
    oem_payload:
      ImageType: BMC
  community.general.redfish_command:
    category: Update
    command: MultipartHTTPPushUpdate
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    update_image_file: ~/images/myupdate.img
    update_targets:
      - /redfish/v1/UpdateService/FirmwareInventory/BMC
    update_custom_oem_header: OemParameters
    update_custom_oem_mime_type: "application/json"
    update_custom_oem_params: "{{ oem_payload | to_json }}"

- name: Perform requested operations to continue the update
  community.general.redfish_command:
    category: Update
    command: PerformRequestedOperations
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    update_handle: /redfish/v1/TaskService/TaskMonitors/735

- name: Insert Virtual Media
  community.general.redfish_command:
    category: Systems
    command: VirtualMediaInsert
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    virtual_media:
      image_url: 'http://example.com/images/SomeLinux-current.iso'
      media_types:
        - CD
        - DVD
    resource_id: 1

- name: Insert Virtual Media
  community.general.redfish_command:
    category: Manager
    command: VirtualMediaInsert
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    virtual_media:
      image_url: 'http://example.com/images/SomeLinux-current.iso'
      media_types:
        - CD
        - DVD
    resource_id: BMC

- name: Eject Virtual Media
  community.general.redfish_command:
    category: Systems
    command: VirtualMediaEject
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    virtual_media:
      image_url: 'http://example.com/images/SomeLinux-current.iso'
    resource_id: 1

- name: Eject Virtual Media
  community.general.redfish_command:
    category: Manager
    command: VirtualMediaEject
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    virtual_media:
      image_url: 'http://example.com/images/SomeLinux-current.iso'
    resource_id: BMC

- name: Restart manager power gracefully
  community.general.redfish_command:
    category: Manager
    command: GracefulRestart
    resource_id: BMC
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Restart manager power gracefully and wait for it to be available
  community.general.redfish_command:
    category: Manager
    command: GracefulRestart
    resource_id: BMC
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    wait: true

- name: Restart manager power gracefully
  community.general.redfish_command:
    category: Manager
    command: PowerGracefulRestart
    resource_id: BMC

- name: Turn manager power off
  community.general.redfish_command:
    category: Manager
    command: PowerForceOff
    resource_id: BMC

- name: Restart manager power forcefully
  community.general.redfish_command:
    category: Manager
    command: PowerForceRestart
    resource_id: BMC

- name: Shutdown manager power gracefully
  community.general.redfish_command:
    category: Manager
    command: PowerGracefulShutdown
    resource_id: BMC

- name: Turn manager power on
  community.general.redfish_command:
    category: Manager
    command: PowerOn
    resource_id: BMC

- name: Reboot manager power
  community.general.redfish_command:
    category: Manager
    command: PowerReboot
    resource_id: BMC

- name: Factory reset manager to defaults
  community.general.redfish_command:
    category: Manager
    command: ResetToDefaults
    resource_id: BMC
    reset_to_defaults_mode: ResetAll

- name: Verify BIOS attributes
  community.general.redfish_command:
    category: Systems
    command: VerifyBiosAttributes
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    bios_attributes:
      SubNumaClustering: "Disabled"
      WorkloadProfile: "Virtualization-MaxPerformance"

[1mRETURN VALUES:[0m

   msg     Message with action result or error description.
        returned: always
        sample: Action was successful
        type: str

   return_values  Dictionary containing command-specific response data
                  from the action.
        returned: on success
        sample:
          update_status:
            handle: /redfish/v1/TaskService/TaskMonitors/735
            messages: []
            resets_requested: []
            ret: true
            status: New
        type: dict

