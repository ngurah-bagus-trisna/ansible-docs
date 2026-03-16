> MODULE [1mcommunity.general.manageiq_alerts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/manageiq_alerts.py)

  The manageiq_alerts module supports adding, updating and deleting
  alerts in ManageIQ.

[1mOPTIONS[0m (red indicates it is required):

   description  The unique alert description in ManageIQ.
                Required when state is "absent" or "present".
        default: null
        type: str

   enabled  Enable or disable the alert. Required if `state=present'.
        default: null
        type: bool

   expression  The alert expression for ManageIQ.
               Can either be in the "Miq Expression" format or the
               "Hash Expression format".
               Required if `state=present'.
        default: null
        type: dict

   expression_type  Expression type.
        choices: [hash, miq]
        default: hash
        type: str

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

   options  Additional alert options, such as notification type and
            frequency.
        default: null
        type: dict

   resource_type  The entity type for the alert in ManageIQ. Required
                  when `state=present'.
        choices: [Vm, ContainerNode, MiqServer, Host, Storage, EmsCluster, ExtManagementSystem, MiddlewareServer]
        default: null
        type: str

   state   `absent' - alert should not exist,
           `present' - alert should exist.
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
- name: Add an alert with a "hash expression" to ManageIQ
  community.general.manageiq_alerts:
    state: present
    description: Test Alert 01
    options:
      notifications:
        email:
          to: ["example@example.com"]
          from: "example@example.com"
    resource_type: ContainerNode
    expression:
      eval_method: hostd_log_threshold
      mode: internal
      options: {}
    enabled: true
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name: Add an alert with a "miq expression" to ManageIQ
  community.general.manageiq_alerts:
    state: present
    description: Test Alert 02
    options:
      notifications:
        email:
          to: ["example@example.com"]
          from: "example@example.com"
    resource_type: Vm
    expression_type: miq
    expression:
      and:
        - CONTAINS:
            tag: Vm.managed-environment
            value: prod
        - not:
          CONTAINS:
            tag: Vm.host.managed-environment
            value: prod
    enabled: true
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name: Delete an alert from ManageIQ
  community.general.manageiq_alerts:
    state: absent
    description: Test Alert 01
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

