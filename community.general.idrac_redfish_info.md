> MODULE [1mcommunity.general.idrac_redfish_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/idrac_redfish_info.py)

  Builds Redfish URIs locally and sends them to remote iDRAC
  controllers to get information back.
  For use with Dell EMC iDRAC operations that require Redfish OEM
  extensions.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Security token for authenticating to iDRAC.
        default: null
        type: str

   [1mbaseuri[0m  Base URI of iDRAC.
        type: str

   [1mcategory[0m  Category to execute on iDRAC.
        type: str

   [1mcommand[0m  List of commands to execute on iDRAC.
            `GetManagerAttributes' returns the list of dicts
            containing iDRAC, LifecycleController and System
            attributes.
        elements: str
        type: list

   password  Password for authenticating to iDRAC.
        default: null
        type: str

   timeout  Timeout in seconds for HTTP requests to iDRAC.
        default: 10
        type: int

   username  Username for authenticating to iDRAC.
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

[1mAUTHOR[0m: Jose Delarosa (@jose-delarosa)

[1mEXAMPLES:[0m
- name: Get Manager attributes with a default of 20 seconds
  community.general.idrac_redfish_info:
    category: Manager
    command: GetManagerAttributes
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
    timeout: 20
  register: result

# Examples to display the value of all or a single iDRAC attribute
- name: Store iDRAC attributes as a fact variable
  ansible.builtin.set_fact:
    idrac_attributes: "{{ result.redfish_facts.entries | selectattr('Id', 'defined') | selectattr('Id', 'equalto', 'iDRACAttributes')
      | list | first }}"

- name: Display all iDRAC attributes
  ansible.builtin.debug:
    var: idrac_attributes

- name: Display the value of 'Syslog.1.SysLogEnable' iDRAC attribute
  ansible.builtin.debug:
    var: idrac_attributes['Syslog.1.SysLogEnable']

# Examples to display the value of all or a single LifecycleController attribute
- name: Store LifecycleController attributes as a fact variable
  ansible.builtin.set_fact:
    lc_attributes: "{{ result.redfish_facts.entries | selectattr('Id', 'defined') | selectattr('Id', 'equalto', 'LCAttributes')
      | list | first }}"

- name: Display LifecycleController attributes
  ansible.builtin.debug:
    var: lc_attributes

- name: Display the value of 'CollectSystemInventoryOnRestart' attribute
  ansible.builtin.debug:
    var: lc_attributes['LCAttributes.1.CollectSystemInventoryOnRestart']

# Examples to display the value of all or a single System attribute
- name: Store System attributes as a fact variable
  ansible.builtin.set_fact:
    system_attributes: "{{ result.redfish_facts.entries | selectattr('Id', 'defined') | selectattr('Id', 'equalto', 'SystemAttributes')
      | list | first }}"

- name: Display System attributes
  ansible.builtin.debug:
    var: system_attributes

- name: Display the value of 'PSRedPolicy'
  ansible.builtin.debug:
    var: system_attributes['ServerPwr.1.PSRedPolicy']

[1mRETURN VALUES:[0m

   msg     Different results depending on task.
        returned: always
        sample: List of Manager attributes
        type: dict

