> MODULE [1mcommunity.general.oneview_fcoe_network[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneview_fcoe_network.py)

  Provides an interface to manage FCoE Network resources. Can create,
  update, or delete.

[1mOPTIONS[0m (red indicates it is required):

   api_version  OneView API Version.
        default: null
        type: int

   config  Path to a JSON configuration file containing the OneView
           client configuration. The configuration file is optional
           and when used should be present in the host running the
           ansible commands. If the file path is not provided, the
           configuration will be loaded from environment variables.
           For links to example configuration files or how to use the
           environment variables verify the notes section.
        default: null
        type: path

   [1mdata[0m    List with FCoE Network properties.
        type: dict

   hostname  IP address or hostname for the appliance.
        default: null
        type: str

   image_streamer_hostname  IP address or hostname for the HPE Image
                            Streamer REST API.
        default: null
        type: str

   password  Password for API authentication.
        default: null
        type: str

   state   Indicates the desired state for the FCoE Network resource.
           `present' will ensure data properties are compliant with
           OneView.
           `absent' will remove the resource from OneView, if it
           exists.
        choices: [present, absent]
        default: present
        type: str

   username  Username for API authentication.
        default: null
        type: str

   validate_etag  When the ETag Validation is enabled, the request
                  will be conditionally processed only if the current
                  ETag for the resource matches the ETag provided in
                  the data.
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

[1mNOTES:[0m
      * A sample configuration file for the config parameter can
        be found at:
        https://github.com/HewlettPackard/oneview-ansible/blob/master/examples/oneview_config-rename.json.
      * Check how to use environment variables for configuration
        at:
        https://github.com/HewlettPackard/oneview-ansible#environment-variables.
      * Additional Playbooks for the HPE OneView Ansible modules
        can be found at:
        https://github.com/HewlettPackard/oneview-ansible/tree/master/examples.
      * The OneView API version used will directly affect
        returned and expected fields in resources. Information
        on setting the desired API version and can be found at:
        https://github.com/HewlettPackard/oneview-ansible#setting-your-oneview-version.

[1mREQUIREMENTS:[0m  Python >= 2.7.9, hpOneView >= 4.0.0


[1mAUTHOR[0m: Felipe Bulsoni (@fgbulsoni)

[1mEXAMPLES:[0m
- name: Ensure that FCoE Network is present using the default configuration
  community.general.oneview_fcoe_network:
    config: '/etc/oneview/oneview_config.json'
    state: present
    data:
      name: Test FCoE Network
      vlanId: 201
  delegate_to: localhost

- name: Update the FCOE network scopes
  community.general.oneview_fcoe_network:
    config: '/etc/oneview/oneview_config.json'
    state: present
    data:
      name: New FCoE Network
      scopeUris:
        - '/rest/scopes/00SC123456'
        - '/rest/scopes/01SC123456'
  delegate_to: localhost

- name: Ensure that FCoE Network is absent
  community.general.oneview_fcoe_network:
    config: '/etc/oneview/oneview_config.json'
    state: absent
    data:
      name: New FCoE Network
  delegate_to: localhost

[1mRETURN VALUES:[0m

   fcoe_network  Has the facts about the OneView FCoE Networks.
        returned: On `state=present'. Can be null.
        type: dict

