> MODULE [1mcommunity.general.lxca_nodes[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/lxca_nodes.py)

  This module returns/displays a inventory details of nodes.

[1mOPTIONS[0m (red indicates it is required):

   [1mauth_url[0m  Lxca HTTPS full web address.
        type: str

   chassis  UUID of chassis, this is string with length greater than
            16.
        default: null
        type: str

   command_options  Options to filter nodes information.
        choices: [nodes, nodes_by_uuid, nodes_by_chassis_uuid, nodes_status_managed, nodes_status_unmanaged]
        default: nodes
        type: str

   [1mlogin_password[0m  The password for use in HTTP basic authentication.
        type: str

   [1mlogin_user[0m  The username for use in HTTP basic authentication.
        type: str

   uuid    UUID of device, this is string with length greater than 16.
        default: null
        type: str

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
      * Additional detail about pylxca can be found at
        https://github.com/lenovo/pylxca.
      * Playbooks using these modules can be found at
        https://github.com/lenovo/ansible.lenovo-lxca.

[1mREQUIREMENTS:[0m  pylxca


[1mAUTHOR[0m: Naval Patel (@navalkp), Prashant Bhosale (@prabhosa)

[1mEXAMPLES:[0m
# get all nodes info
- name: Get nodes data from LXCA
  community.general.lxca_nodes:
    login_user: USERID
    login_password: Password
    auth_url: "https://10.243.15.168"
    command_options: nodes

# get specific nodes info by uuid
- name: Get nodes data from LXCA
  community.general.lxca_nodes:
    login_user: USERID
    login_password: Password
    auth_url: "https://10.243.15.168"
    uuid: "3C737AA5E31640CE949B10C129A8B01F"
    command_options: nodes_by_uuid

# get specific nodes info by chassis uuid
- name: Get nodes data from LXCA
  community.general.lxca_nodes:
    login_user: USERID
    login_password: Password
    auth_url: "https://10.243.15.168"
    chassis: "3C737AA5E31640CE949B10C129A8B01F"
    command_options: nodes_by_chassis_uuid

# get managed nodes
- name: Get nodes data from LXCA
  community.general.lxca_nodes:
    login_user: USERID
    login_password: Password
    auth_url: "https://10.243.15.168"
    command_options: nodes_status_managed

# get unmanaged nodes
- name: Get nodes data from LXCA
  community.general.lxca_nodes:
    login_user: USERID
    login_password: Password
    auth_url: "https://10.243.15.168"
    command_options: nodes_status_unmanaged

[1mRETURN VALUES:[0m

   result  Nodes detail from lxca.
        returned: always
        sample:
          nodeList:
          - machineType: '6241'
            model: AC1
            type: Rack-TowerServer
            uuid: 118D2C88C8FD11E4947B6EAE8B4BDCDF
          - machineType: '8871'
            model: AC1
            type: Rack-TowerServer
            uuid: 223D2C88C8FD11E4947B6EAE8B4BDCDF
        type: dict

