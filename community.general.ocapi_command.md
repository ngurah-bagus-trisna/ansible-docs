> MODULE [1mcommunity.general.ocapi_command[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ocapi_command.py)

  Builds OCAPI URIs locally and sends them to remote OOB controllers
  to perform an action.
  Manages OOB controller such as Indicator LED, Reboot, Power Mode,
  Firmware Update.

[1mOPTIONS[0m (red indicates it is required):

   [1mbaseuri[0m  Base URI of OOB controller.
        type: str

   [1mcategory[0m  Category to execute on OOB controller.
        type: str

   [1mcommand[0m  Command to execute on OOB controller.
        type: str

   job_name  For `command=DeleteJob' command, the name of the job to
             delete.
        default: null
        type: str

   [1mpassword[0m  Password for authenticating to OOB controller.
        type: str

   proxy_slot_number  For proxied inband requests, the slot number of
                      the IOM. Only applies if `baseuri' is a proxy
                      server.
        default: null
        type: int

   timeout  Timeout in seconds for URL requests to OOB controller.
        default: 10
        type: int

   update_image_path  For `command=FWUpload', the path on the local
                      filesystem of the firmware update image.
        default: null
        type: str

   [1musername[0m  Username for authenticating to OOB controller.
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

[1mAUTHOR[0m: Mike Moerk (@mikemoerk)

[1mEXAMPLES:[0m
- name: Set the power state to low
  community.general.ocapi_command:
    category: Chassis
    command: PowerModeLow
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set the power state to normal
  community.general.ocapi_command:
    category: Chassis
    command: PowerModeNormal
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
- name: Set chassis indicator LED to on
  community.general.ocapi_command:
    category: Chassis
    command: IndicatorLedOn
    baseuri: "{{ baseuri }}"
    proxy_slot_number: 2
    username: "{{ username }}"
    password: "{{ password }}"
- name: Set chassis indicator LED to off
  community.general.ocapi_command:
    category: Chassis
    command: IndicatorLedOff
    baseuri: "{{ baseuri }}"
    proxy_slot_number: 2
    username: "{{ username }}"
    password: "{{ password }}"
- name: Reset Enclosure
  community.general.ocapi_command:
    category: Systems
    command: PowerGracefulRestart
    baseuri: "{{ baseuri }}"
    proxy_slot_number: 2
    username: "{{ username }}"
    password: "{{ password }}"
- name: Firmware Upload
  community.general.ocapi_command:
    category: Update
    command: FWUpload
    baseuri: "iom1.wdc.com"
    proxy_slot_number: 2
    username: "{{ username }}"
    password: "{{ password }}"
    update_image_path: "/path/to/firmware.tar.gz"
- name: Firmware Update
  community.general.ocapi_command:
    category: Update
    command: FWUpdate
    baseuri: "iom1.wdc.com"
    proxy_slot_number: 2
    username: "{{ username }}"
    password: "{{ password }}"
- name: Firmware Activate
  community.general.ocapi_command:
    category: Update
    command: FWActivate
    baseuri: "iom1.wdc.com"
    proxy_slot_number: 2
    username: "{{ username }}"
    password: "{{ password }}"
- name: Delete Job
  community.general.ocapi_command:
    category: Jobs
    command: DeleteJob
    job_name: FirmwareUpdate
    baseuri: "{{ baseuri }}"
    proxy_slot_number: 2
    username: "{{ username }}"
    password: "{{ password }}"

[1mRETURN VALUES:[0m

   jobUri  URI to use to monitor status of the operation. Returned for
           async commands such as Firmware Update, Firmware Activate.
        returned: when supported
        sample: https://ioma.wdc.com/Storage/Devices/openflex-data24-usalp03020qb0003/Jobs/FirmwareUpdate/
        type: str

   msg     Message with action result or error description.
        returned: always
        sample: Action was successful
        type: str

   operationStatusId  OCAPI State ID (see OCAPI documentation for
                      possible values).
        returned: when supported
        sample: 2
        type: int

