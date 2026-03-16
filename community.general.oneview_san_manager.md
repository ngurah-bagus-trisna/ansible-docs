> MODULE [1mcommunity.general.oneview_san_manager[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneview_san_manager.py)

  Provides an interface to manage SAN Manager resources. Can create,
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

   [1mdata[0m    List with SAN Manager properties.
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

   state   Indicates the desired state for the Uplink Set resource.
           `present' ensures data properties are compliant with
           OneView.
           `absent' removes the resource from OneView, if it exists.
           `connection_information_set' updates the connection
           information for the SAN Manager. This operation is
           non-idempotent.
        choices: [present, absent, connection_information_set]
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

[1mREQUIREMENTS:[0m  Python >= 2.7.9, hpOneView >= 3.1.1


[1mAUTHOR[0m: Felipe Bulsoni (@fgbulsoni), Thiago Miotto (@tmiotto), Adriane Cardozo (@adriane-cardozo)

[1mEXAMPLES:[0m
- name: Creates a Device Manager for the Brocade SAN provider with the given hostname and credentials
  community.general.oneview_san_manager:
    config: /etc/oneview/oneview_config.json
    state: present
    data:
      providerDisplayName: Brocade Network Advisor
      connectionInfo:
        - name: Host
          value: 172.18.15.1
        - name: Port
          value: 5989
        - name: Username
          value: username
        - name: Password
          value: password
        - name: UseSsl
          value: true
  delegate_to: localhost

- name: Ensure a Device Manager for the Cisco SAN Provider is present
  community.general.oneview_san_manager:
    config: /etc/oneview/oneview_config.json
    state: present
    data:
      name: 172.18.20.1
      providerDisplayName: Cisco
      connectionInfo:
        - name: Host
          value: 172.18.20.1
        - name: SnmpPort
          value: 161
        - name: SnmpUserName
          value: admin
        - name: SnmpAuthLevel
          value: authnopriv
        - name: SnmpAuthProtocol
          value: sha
        - name: SnmpAuthString
          value: password
  delegate_to: localhost

- name: Sets the SAN Manager connection information
  community.general.oneview_san_manager:
    config: /etc/oneview/oneview_config.json
    state: connection_information_set
    data:
      connectionInfo:
        - name: Host
          value: '172.18.15.1'
        - name: Port
          value: '5989'
        - name: Username
          value: 'username'
        - name: Password
          value: 'password'
        - name: UseSsl
          value: true
  delegate_to: localhost

- name: Refreshes the SAN Manager
  community.general.oneview_san_manager:
    config: /etc/oneview/oneview_config.json
    state: present
    data:
      name: 172.18.15.1
      refreshState: RefreshPending
  delegate_to: localhost

- name: Delete the SAN Manager recently created
  community.general.oneview_san_manager:
    config: /etc/oneview/oneview_config.json
    state: absent
    data:
      name: '172.18.15.1'
  delegate_to: localhost

[1mRETURN VALUES:[0m

   san_manager  Has the OneView facts about the SAN Manager.
        returned: On `state=present'. Can be null.
        type: dict

