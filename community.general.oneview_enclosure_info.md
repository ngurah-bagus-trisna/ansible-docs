> MODULE [1mcommunity.general.oneview_enclosure_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneview_enclosure_info.py)

  Retrieve information about one or more of the Enclosures from
  OneView.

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

   name    Enclosure name.
        default: null
        type: str

   options  List with options to gather additional information about
            an Enclosure and related resources. Options allowed:
            `script', `environmentalConfiguration', and `utilization'.
            For the option `utilization', you can provide specific
            parameters.
        default: null
        elements: raw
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


[1mAUTHOR[0m: Felipe Bulsoni (@fgbulsoni), Thiago Miotto (@tmiotto), Adriane Cardozo (@adriane-cardozo)

[1mEXAMPLES:[0m
- name: Gather information about all Enclosures
  community.general.oneview_enclosure_info:
    hostname: 172.16.101.48
    username: administrator
    password: my_password
    api_version: 500
  no_log: true
  delegate_to: localhost
  register: result

- name: Print fetched information about Enclosures
  ansible.builtin.debug:
    msg: "{{ result.enclosures }}"

- name: Gather paginated, filtered and sorted information about Enclosures
  community.general.oneview_enclosure_info:
    params:
      start: 0
      count: 3
      sort: name:descending
      filter: status=OK
    hostname: 172.16.101.48
    username: administrator
    password: my_password
    api_version: 500
  no_log: true
  delegate_to: localhost
  register: result

- name: Print fetched information about paginated, filtered and sorted list of Enclosures
  ansible.builtin.debug:
    msg: "{{ result.enclosures }}"

- name: Gather information about an Enclosure by name
  community.general.oneview_enclosure_info:
    name: Enclosure-Name
    hostname: 172.16.101.48
    username: administrator
    password: my_password
    api_version: 500
  no_log: true
  delegate_to: localhost
  register: result

- name: Print fetched information about Enclosure found by name
  ansible.builtin.debug:
    msg: "{{ result.enclosures }}"

- name: Gather information about an Enclosure by name with options
  community.general.oneview_enclosure_info:
    name: Test-Enclosure
    options:
      - script                     # optional
      - environmentalConfiguration # optional
      - utilization                # optional
    hostname: 172.16.101.48
    username: administrator
    password: my_password
    api_version: 500
  no_log: true
  delegate_to: localhost
  register: result

- name: Print fetched information about Enclosure found by name
  ansible.builtin.debug:
    msg: "{{ result.enclosures }}"

- name: Print fetched information about Enclosure Script
  ansible.builtin.debug:
    msg: "{{ result.enclosure_script }}"

- name: Print fetched information about Enclosure Environmental Configuration
  ansible.builtin.debug:
    msg: "{{ result.enclosure_environmental_configuration }}"

- name: Print fetched information about Enclosure Utilization
  ansible.builtin.debug:
    msg: "{{ result.enclosure_utilization }}"

- name: "Gather information about an Enclosure with temperature data at a resolution of one sample per day, between two
    specified dates"
  community.general.oneview_enclosure_info:
    name: Test-Enclosure
    options:
      - utilization:               # optional
          fields: AmbientTemperature
          filter:
            - startDate=2016-07-01T14:29:42.000Z
            - endDate=2017-07-01T03:29:42.000Z
          view: day
          refresh: false
    hostname: 172.16.101.48
    username: administrator
    password: my_password
    api_version: 500
  no_log: true
  delegate_to: localhost
  register: result

- name: Print fetched information about Enclosure found by name
  ansible.builtin.debug:
    msg: "{{ result.enclosures }}"

- name: Print fetched information about Enclosure Utilization
  ansible.builtin.debug:
    msg: "{{ result.enclosure_utilization }}"

[1mRETURN VALUES:[0m

   enclosure_environmental_configuration  Has all the OneView
                                          information about the
                                          environmental configuration
                                          of an Enclosure.
        returned: When requested, but can be null.
        type: dict

   enclosure_script  Has all the OneView information about the script
                     of an Enclosure.
        returned: When requested, but can be null.
        type: str

   enclosure_utilization  Has all the OneView information about the
                          utilization of an Enclosure.
        returned: When requested, but can be null.
        type: dict

   enclosures  Has all the OneView information about the Enclosures.
        returned: Always, but can be null.
        type: dict

