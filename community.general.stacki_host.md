> MODULE [1mcommunity.general.stacki_host[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/stacki_host.py)

  Use this module to add or remove hosts to a stacki front-end using
  API.
  Information on stacki can be found at
  https://github.com/StackIQ/stacki.

[1mOPTIONS[0m (red indicates it is required):

   appliance  Appliance to be used in host creation.
              Required if `state=present' and host does not yet exist.
        default: backend
        type: str

   force_install  Set value to `true' to force node into install state
                  if it already exists in stacki.
        default: false
        type: bool

   [1mname[0m    Name of the host to be added to Stacki.
        type: str

   network  Network to be configured in the host.
            Currently not used by the module.
        default: private
        type: str

   prim_intf  Name of the primary network interface.
              Currently not used by the module.
        default: null
        type: str

   prim_intf_ip  IP Address for the primary network interface.
                 Currently not used by the module.
        default: null
        type: str

   prim_intf_mac  MAC Address for the primary PXE boot network
                  interface.
                  Currently not used by the module.
        default: null
        type: str

   rack    Rack to be used in host creation.
           Required if `state=present' and host does not yet exist.
        default: 0
        type: int

   rank    Rank to be used in host creation.
           In Stacki terminology, the rank is the position of the
           machine in a rack.
           Required if `state=present' and host does not yet exist.
        default: 0
        type: int

   [1mstacki_endpoint[0m  URL for the Stacki API Endpoint.
        type: str

   [1mstacki_password[0m  Password for authenticating with Stacki API, but
                    if not specified, the environment variable
                    `stacki_password' is used instead.
        type: str

   [1mstacki_user[0m  Username for authenticating with Stacki API, but if
                not specified, the environment variable `stacki_user'
                is used instead.
        type: str

   state   Set value to the desired state for the specified host.
        choices: [absent, present]
        default: present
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

[1mAUTHOR[0m: Hugh Ma (@bbyhuy) <Hugh.Ma@flextronics.com>

[1mEXAMPLES:[0m
- name: Add a host named test-1
  community.general.stacki_host:
    name: test-1
    stacki_user: usr
    stacki_password: pwd
    stacki_endpoint: url
    prim_intf_mac: mac_addr
    prim_intf_ip: x.x.x.x
    prim_intf: eth0

- name: Remove a host named test-1
  community.general.stacki_host:
    name: test-1
    stacki_user: usr
    stacki_password: pwd
    stacki_endpoint: url
    state: absent

[1mRETURN VALUES:[0m

   changed  Response to whether or not the API call completed
            successfully.
        returned: always
        sample: true
        type: bool

   stdout  The set of responses from the commands.
        returned: always
        sample: ['...', '...']
        type: list

   stdout_lines  The value of stdout split into a list.
        returned: always
        sample: [['...', '...'], ['...'], ['...']]
        type: list

