> MODULE [1mcommunity.general.oneview_datacenter_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneview_datacenter_info.py)

  Retrieve information about the OneView Data Centers.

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

   hostname  IP address or hostname for the appliance.
        default: null
        type: str

   image_streamer_hostname  IP address or hostname for the HPE Image
                            Streamer REST API.
        default: null
        type: str

   name    Data Center name.
        default: null
        type: str

   options  Retrieve additional information. Options available:
            `visualContent'.
        default: null
        elements: str
        type: list

   params  List of parameters to delimit, filter and sort the list of
           resources.
           Parameter keys allowed are:
           `start': The first item to return, using 0-based indexing.
           `count': The number of resources to return.
           `filter': A general filter/query string to narrow the list
           of items returned.
           `sort': The sort order of the returned data set.
        default: null
        type: dict

   password  Password for API authentication.
        default: null
        type: str

   username  Username for API authentication.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full
        version_added: 3.3.0
        version_added_collection: community.general

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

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

[1mREQUIREMENTS:[0m  Python >= 2.7.9, hpOneView >= 2.0.1


[1mAUTHOR[0m: Alex Monteiro (@aalexmonteiro), Madhav Bharadwaj (@madhav-bharadwaj), Priyanka Sood (@soodpr), Ricardo Galeno (@ricardogpsf)

[1mEXAMPLES:[0m
- name: Gather information about all Data Centers
  community.general.oneview_datacenter_info:
    hostname: 172.16.101.48
    username: administrator
    password: my_password
    api_version: 500
  delegate_to: localhost
  register: result

- name: Print fetched information about Data Centers
  ansible.builtin.debug:
    msg: "{{ result.datacenters }}"

- name: Gather paginated, filtered and sorted information about Data Centers
  community.general.oneview_datacenter_info:
    hostname: 172.16.101.48
    username: administrator
    password: my_password
    api_version: 500
    params:
      start: 0
      count: 3
      sort: 'name:descending'
      filter: 'state=Unmanaged'
  register: result

- name: Print fetched information about paginated, filtered and sorted list of Data Centers
  ansible.builtin.debug:
    msg: "{{ result.datacenters }}"

- name: Gather information about a Data Center by name
  community.general.oneview_datacenter_info:
    hostname: 172.16.101.48
    username: administrator
    password: my_password
    api_version: 500
    name: "My Data Center"
  delegate_to: localhost
  register: result

- name: Print fetched information about Data Center found by name
  ansible.builtin.debug:
    msg: "{{ result.datacenters }}"

- name: Gather information about the Data Center Visual Content
  community.general.oneview_datacenter_info:
    hostname: 172.16.101.48
    username: administrator
    password: my_password
    api_version: 500
    name: "My Data Center"
    options:
      - visualContent
  delegate_to: localhost
  register: result

- name: Print fetched information about Data Center found by name
  ansible.builtin.debug:
    msg: "{{ result.datacenters }}"

- name: Print fetched information about Data Center Visual Content
  ansible.builtin.debug:
    msg: "{{ result.datacenter_visual_content }}"

[1mRETURN VALUES:[0m

   datacenter_visual_content  Has information about the Data Center
                              Visual Content.
        returned: When requested, but can be null.
        type: dict

   datacenters  Has all the OneView information about the Data
                Centers.
        returned: Always, but can be null.
        type: dict

