> MODULE [1mcommunity.general.spectrum_device[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/spectrum_device.py)

  This module allows you to create and delete devices in CA Spectrum
  https://www.ca.com/us/products/ca-spectrum.html.
  Tested on CA Spectrum 9.4.2, 10.1.1 and 10.2.1.

[1mOPTIONS[0m (red indicates it is required):

   agentport  UDP port used for SNMP discovery.
        default: 161
        type: int

   [1mcommunity[0m  SNMP community used for device discovery.
              Required when `state=present'.
        type: str

   [1mdevice[0m  IP address of the device.
           If a hostname is given, it will be resolved to the IP
           address.
        aliases: [host, name]
        type: str

   [1mlandscape[0m  Landscape handle of the SpectroServer to which add or
              remove the device.
        type: str

   state   On `present' creates the device when it does not exist.
           On `absent' removes the device when it exists.
        choices: [present, absent]
        default: present
        type: str

   [1murl[0m     HTTP, HTTPS URL of the Oneclick server in the form
           `(http|https)://host.domain[:port]'.
        aliases: [oneclick_url]
        type: str

   [1murl_password[0m  Oneclick user password.
        aliases: [oneclick_password]
        type: str

   [1murl_username[0m  Oneclick user name.
        aliases: [oneclick_user]
        type: str

   use_proxy  If `false', it will not use a proxy, even if one is
              defined in an environment variable on the target hosts.
        default: true
        type: bool

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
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
      * The devices will be created inside the [4mUniverse[0m
        container of the specified landscape.
      * All the operations will be performed only on the
        specified landscape.

[1mAUTHOR[0m: Renato Orgito (@orgito)

[1mEXAMPLES:[0m
- name: Add device to CA Spectrum
  local_action:
    module: spectrum_device
    device: '{{ ansible_host }}'
    community: secret
    landscape: '0x100000'
    oneclick_url: http://oneclick.example.com:8080
    oneclick_user: username
    oneclick_password: password
    state: present


- name: Remove device from CA Spectrum
  local_action:
    module: spectrum_device
    device: '{{ ansible_host }}'
    landscape: '{{ landscape_handle }}'
    oneclick_url: http://oneclick.example.com:8080
    oneclick_user: username
    oneclick_password: password
    use_proxy: false
    state: absent

[1mRETURN VALUES:[0m

   device  Device data when `state=present'.
        returned: success
        sample:
          address: 10.10.5.1
          landscape: '0x100000'
          model_handle: '0x1007ab'
        type: dict

