> MODULE [1mcommunity.general.spectrum_model_attrs[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/spectrum_model_attrs.py)

  This module can be used to enforce a model's attributes in CA
  Spectrum.

[1mOPTIONS[0m (red indicates it is required):

   [1mattributes[0m  A list of attribute names and values to enforce.
               All values and parameters are case sensitive and must
               be provided as strings only.
        elements: dict
        type: list
        suboptions:

           [1mname[0m  Attribute name OR hex ID.
                 Currently defined names are:
                 `App_Manufacturer' (`0x230683');
                 `CollectionsModelNameString' (`0x12adb');
                 `Condition' (`0x1000a');
                 `Criticality' (`0x1290c');
                 `DeviceType' (`0x23000e');
                 `isManaged' (`0x1295d');
                 `Model_Class' (`0x11ee8');
                 `Model_Handle' (`0x129fa');
                 `Model_Name' (`0x1006e');
                 `Modeltype_Handle' (`0x10001');
                 `Modeltype_Name' (`0x10000');
                 `Network_Address' (`0x12d7f');
                 `Notes' (`0x11564');
                 `ServiceDesk_Asset_ID' (`0x12db9');
                 `TopologyModelNameString' (`0x129e7');
                 `sysDescr' (`0x10052');
                 `sysName' (`0x10b5b');
                 `Vendor_Name' (`0x11570');
                 `Description' (`0x230017').
                 Hex IDs are the direct identifiers in Spectrum and
                 will always work.
                 To lookup hex IDs go to the UI: Locator -> Devices ->
                 By Model Name -> <enter any model> -> Attributes tab.
          type: str

           [1mvalue[0m  Attribute value. Empty strings should be `""' or
                  `null'.
          type: str

   [1mname[0m    Model name.
        type: str

   [1mtype[0m    Model type.
        type: str

   [1murl[0m     URL of OneClick server.
        type: str

   [1murl_password[0m  OneClick password.
        aliases: [password]
        type: str

   [1murl_username[0m  OneClick username.
        aliases: [username]
        type: str

   use_proxy  If `false', it will not use a proxy, even if one is
              defined in an environment variable on the target hosts.
        default: true
        type: bool

   validate_certs  Validate SSL certificates. Only change this to
                   `false' if you can guarantee that you are talking
                   to the correct endpoint and there is no
                   man-in-the-middle attack happening.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * Tested on CA Spectrum version 10.4.2.0.189.
      * Model creation and deletion are not possible with this
        module. For that use community.general.spectrum_device
        instead.

[1mAUTHOR[0m: Tyler Gates (@tgates81)

[1mEXAMPLES:[0m
- name: Enforce maintenance mode for modelxyz01 with a note about why
  community.general.spectrum_model_attrs:
    url: "http://oneclick.url.com"
    username: "{{ oneclick_username }}"
    password: "{{ oneclick_password }}"
    name: "modelxyz01"
    type: "Host_Device"
    validate_certs: true
    attributes:
      - name: "isManaged"
        value: "false"
      - name: "Notes"
        value: "MM set on {{ ansible_date_time.iso8601 }} via CO {{ CO }} by {{ tower_user_name | default(ansible_user_id) }}"
  delegate_to: localhost
  register: spectrum_model_attrs_status

[1mRETURN VALUES:[0m

   changed_attrs  Dictionary of changed name or hex IDs (whichever was
                  specified) to their new corresponding values.
        returned: always
        sample:
          Notes: MM set on 2021-02-03T22:04:02Z via CO CO9999 by tgates
          isManaged: 'true'
        type: dict

   msg     Informational message on the job result.
        returned: always
        sample: Success
        type: str

