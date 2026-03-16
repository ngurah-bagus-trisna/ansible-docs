> MODULE [1mcommunity.general.hpilo_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hpilo_info.py)

  This module gathers information on a specific system using its HP
  iLO interface. These information includes hardware and network
  related information useful for provisioning (for example macaddress,
  uuid).
  This module requires the `hpilo' python module.

[1mOPTIONS[0m (red indicates it is required):

   [1mhost[0m    The HP iLO hostname/address that is linked to the physical
           system.
        type: str

   login   The login name to authenticate to the HP iLO interface.
        default: Administrator
        type: str

   password  The password to authenticate to the HP iLO interface.
        default: admin
        type: str

   ssl_version  Change the ssl_version used.
        choices: [SSLv3, SSLv23, TLSv1, TLSv1_1, TLSv1_2]
        default: TLSv1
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

[1mNOTES:[0m
      * This module ought to be run from a system that can
        access the HP iLO interface directly, either by using
        `local_action' or using `delegate_to'.

[1mREQUIREMENTS:[0m  hpilo


[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Gather facts from a HP iLO interface only if the system is an HP server
  community.general.hpilo_info:
    host: YOUR_ILO_ADDRESS
    login: YOUR_ILO_LOGIN
    password: YOUR_ILO_PASSWORD
  when: cmdb_hwmodel.startswith('HP ')
  delegate_to: localhost
  register: results

- ansible.builtin.fail:
    msg: 'CMDB serial ({{ cmdb_serialno }}) does not match hardware serial ({{ results.hw_system_serial }}) !'
  when: cmdb_serialno != results.hw_system_serial

[1mRETURN VALUES:[0m

   host_power_status  Power status of host.
                      Will be one of `ON', `OFF' and `UNKNOWN'.
        returned: always
        sample: 'ON'
        type: str

   hw_bios_date  BIOS date.
        returned: always
        sample: 05/05/2011
        type: str

   hw_bios_version  BIOS version.
        returned: always
        sample: P68
        type: str

   hw_ethX  Interface information (for each interface).
        returned: always
        sample: [{macaddress: '00:11:22:33:44:55', macaddress_dash: 00-11-22-33-44-55}]
        type: dict

   hw_eth_ilo  Interface information (for the iLO network interface).
        returned: always
        sample: [{macaddress: '00:11:22:33:44:BA'}, {macaddress_dash: 00-11-22-33-44-BA}]
        type: dict

   hw_product_name  Product name.
        returned: always
        sample: ProLiant DL360 G7
        type: str

   hw_product_uuid  Product UUID.
        returned: always
        sample: ef50bac8-2845-40ff-81d9-675315501dac
        type: str

   hw_system_serial  System serial number.
        returned: always
        sample: ABC12345D6
        type: str

   hw_uuid  Hardware UUID.
        returned: always
        sample: 123456ABC78901D2
        type: str

