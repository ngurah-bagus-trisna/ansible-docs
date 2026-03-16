> MODULE [1mcommunity.general.ocapi_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ocapi_info.py)

  Builds OCAPI URIs locally and sends them to remote OOB controllers
  to get information back.

[1mOPTIONS[0m (red indicates it is required):

   [1mbaseuri[0m  Base URI of OOB controller.
        type: str

   [1mcategory[0m  Category to execute on OOB controller.
        type: str

   [1mcommand[0m  Command to execute on OOB controller.
        type: str

   job_name  Name of job for fetching status.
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

   [1musername[0m  Username for authenticating to OOB controller.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mAUTHOR[0m: Mike Moerk (@mikemoerk)

[1mEXAMPLES:[0m
- name: Get job status
  community.general.ocapi_info:
    category: Status
    command: JobStatus
    baseuri: "http://iom1.wdc.com"
    jobName: FirmwareUpdate
    username: "{{ username }}"
    password: "{{ password }}"

[1mRETURN VALUES:[0m

   details  Details of the relevant operation. Applies to
            `command=JobStatus'.
        elements: str
        returned: when supported
        type: list

   msg     Message with action result or error description.
        returned: always
        sample: Action was successful
        type: str

   operationHealth  Health of the operation. Applies to
                    `command=JobStatus'. See OCAPI documentation for
                    details.
        returned: when supported
        sample: OK
        type: str

   operationHealthId  Integer value for health of the operation
                      (corresponds to `operationHealth'). Applies to
                      `command=JobStatus'. See OCAPI documentation for
                      details.
        returned: when supported
        sample: OK
        type: str

   operationStatus  Status of the relevant operation. Applies to
                    `command=JobStatus'. See OCAPI documentation for
                    details.
        returned: when supported
        sample: Activate needed
        type: str

   operationStatusId  Integer value of status (corresponds to
                      operationStatus). Applies to
                      `command=JobStatus'. See OCAPI documentation for
                      details.
        returned: when supported
        sample: 65540
        type: int

   percentComplete  Percent complete of the relevant operation.
                    Applies to `command=JobStatus'.
        returned: when supported
        sample: 99
        type: int

   status  Dictionary containing status information.  See OCAPI
           documentation for details.
        returned: when supported
        sample:
          Details:
          - None
          Health:
          - ID: 5
            Name: OK
          State:
            ID: 16
            Name: In service
        type: dict

