> MODULE [1mcommunity.general.manageiq_alert_profiles[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/manageiq_alert_profiles.py)

  The manageiq_alert_profiles module supports adding, updating and
  deleting alert profiles in ManageIQ.

[1mOPTIONS[0m (red indicates it is required):

   alerts  List of alert descriptions to assign to this profile.
           Required if `state=present'.
        default: null
        elements: str
        type: list

   manageiq_connection  ManageIQ connection configuration information.
        default: null
        type: dict
        suboptions:

           ca_cert  The path to a CA bundle file or directory with
                    certificates.
          aliases: [ca_bundle_path]
          default: null
          type: str

           password  ManageIQ password. `MIQ_PASSWORD' environment
                     variable if set. Otherwise, required if no token
                     is passed in.
          default: null
          type: str

           token  ManageIQ token. `MIQ_TOKEN' environment variable if
                  set. Otherwise, required if no username or password
                  is passed in.
          default: null
          type: str

           url  ManageIQ environment URL. `MIQ_URL' environment
                variable if set. Otherwise, it is required to pass it.
          default: null
          type: str

           username  ManageIQ username. `MIQ_USERNAME' environment
                     variable if set. Otherwise, required if no token
                     is passed in.
          default: null
          type: str

           validate_certs  Whether SSL certificates should be verified
                           for HTTPS requests.
          aliases: [verify_ssl]
          default: true
          type: bool

   [1mname[0m    The unique alert profile name in ManageIQ.
        type: str

   notes   Optional notes for this profile.
        default: null
        type: str

   resource_type  The resource type for the alert profile in ManageIQ.
                  Required when `state=present'.
        choices: [Vm, ContainerNode, MiqServer, Host, Storage, EmsCluster, ExtManagementSystem, MiddlewareServer]
        default: null
        type: str

   state   `absent' - alert profile should not exist,
           `present' - alert profile should exist.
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

[1mREQUIREMENTS:[0m  manageiq-client
        https://github.com/ManageIQ/manageiq-api-client-python/


[1mAUTHOR[0m: Elad Alfassa (@elad661) <ealfassa@redhat.com>

[1mEXAMPLES:[0m
- name: Add an alert profile to ManageIQ
  community.general.manageiq_alert_profiles:
    state: present
    name: Test profile
    resource_type: ContainerNode
    alerts:
      - Test Alert 01
      - Test Alert 02
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name: Delete an alert profile from ManageIQ
  community.general.manageiq_alert_profiles:
    state: absent
    name: Test profile
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

