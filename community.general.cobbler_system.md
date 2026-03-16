> MODULE [1mcommunity.general.cobbler_system[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/cobbler_system.py)

  Add, modify or remove systems in Cobbler.

[1mOPTIONS[0m (red indicates it is required):

   host    The name or IP address of the Cobbler system.
        default: 127.0.0.1
        type: str

   interfaces  A list of dictionaries containing interface options.
        default: null
        type: dict

   name    The system name to manage.
        default: null
        type: str

   password  The password to log in to Cobbler.
        default: null
        type: str

   port    Port number to be used for REST connection.
           The default value depends on parameter `use_ssl'.
        default: null
        type: int

   properties  A dictionary with system properties.
        default: null
        type: dict

   state   Whether the system should be present, absent or a query is
           made.
        choices: [absent, present, query]
        default: present
        type: str

   sync    Sync on changes.
           Concurrently syncing Cobbler is bound to fail.
        default: false
        type: bool

   use_ssl  If `false', an HTTP connection will be used instead of the
            default HTTPS connection.
        default: true
        type: bool

   username  The username to log in to Cobbler.
        default: cobbler
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only set to `false' when used on
                   personally controlled sites using self-signed
                   certificates.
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
        support: full

[1mNOTES:[0m
      * Concurrently syncing Cobbler is bound to fail with weird
        errors.
      * On Python 2.7.8 and older (such as RHEL7) you may need
        to tweak the Python behaviour to disable certificate
        validation. More information at Certificate verification
        in Python standard library HTTP clients
        <https://access.redhat.com/articles/2039753>.

[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Ensure the system exists in Cobbler
  community.general.cobbler_system:
    host: cobbler01
    username: cobbler
    password: MySuperSecureP4sswOrd
    name: myhost
    properties:
      profile: CentOS6-x86_64
      name_servers: [2.3.4.5, 3.4.5.6]
      name_servers_search: foo.com, bar.com
    interfaces:
      eth0:
        macaddress: 00:01:02:03:04:05
        ipaddress: 1.2.3.4
  delegate_to: localhost

- name: Enable network boot in Cobbler
  community.general.cobbler_system:
    host: bdsol-aci-cobbler-01
    username: cobbler
    password: ins3965!
    name: bdsol-aci51-apic1.cisco.com
    properties:
      netboot_enabled: true
    state: present
  delegate_to: localhost

- name: Query all systems in Cobbler
  community.general.cobbler_system:
    host: cobbler01
    username: cobbler
    password: MySuperSecureP4sswOrd
    state: query
  register: cobbler_systems
  delegate_to: localhost

- name: Query a specific system in Cobbler
  community.general.cobbler_system:
    host: cobbler01
    username: cobbler
    password: MySuperSecureP4sswOrd
    name: '{{ inventory_hostname }}'
    state: query
  register: cobbler_properties
  delegate_to: localhost

- name: Ensure the system does not exist in Cobbler
  community.general.cobbler_system:
    host: cobbler01
    username: cobbler
    password: MySuperSecureP4sswOrd
    name: myhost
    state: absent
  delegate_to: localhost

[1mRETURN VALUES:[0m

   system  (Resulting) information about the system we are working
           with.
        returned: when `name' is provided
        type: dict

   systems  List of systems.
        returned: `state=query' and `name' is not provided
        type: list

