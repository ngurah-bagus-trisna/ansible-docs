> MODULE [1mcommunity.general.one_service[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/one_service.py)

  Manage OpenNebula services.

[1mOPTIONS[0m (red indicates it is required):

   api_password  Password of the user to login into OpenNebula OneFlow
                 API server. If not set then the value of the
                 `ONEFLOW_PASSWORD' environment variable is used.
        default: null
        type: str

   api_url  URL of the OpenNebula OneFlow API server.
            It is recommended to use HTTPS so that the
            username/password are not transferred over the network
            unencrypted.
            If not set then the value of the `ONEFLOW_URL' environment
            variable is used.
        default: null
        type: str

   api_username  Name of the user to login into the OpenNebula OneFlow
                 API server. If not set then the value of the
                 `ONEFLOW_USERNAME' environment variable is used.
        default: null
        type: str

   cardinality  Number of VMs for the specified role.
        default: null
        type: int

   custom_attrs  Dictionary of key/value custom attributes which will
                 be used when instantiating a new service.
        default: {}
        type: dict

   force   Force the new cardinality even if it is outside the limits.
        default: false
        type: bool

   group_id  ID of the group which will be set as the group of the
             service.
        default: null
        type: int

   mode    Set permission mode of a service instance in octet format,
           for example `0600' to give owner `use' and `manage' and
           nothing to group and others.
        default: null
        type: str

   owner_id  ID of the user which will be set as the owner of the
             service.
        default: null
        type: int

   role    Name of the role whose cardinality should be changed.
        default: null
        type: str

   service_id  ID of a service instance that you would like to manage.
        default: null
        type: int

   service_name  Name of a service instance that you would like to
                 manage.
        default: null
        type: str

   state   `present' - instantiate a service from a template specified
           with `template_id' or `template_name'.
           `absent' - terminate an instance of a service specified
           with `template_id' or `template_name'.
        choices: [present, absent]
        default: present
        type: str

   template_id  ID of a service template to use to create a new
                instance of a service.
        default: null
        type: int

   template_name  Name of service template to use to create a new
                  instance of a service.
        default: null
        type: str

   unique  Setting `unique=true' will make sure that there is only one
           service instance running with a name set with
           `service_name' when instantiating a service from a template
           specified with `template_id' or `template_name'. Check
           examples below.
        default: false
        type: bool

   wait    Wait for the instance to reach RUNNING state after
           DEPLOYING or COOLDOWN state after SCALING.
        default: false
        type: bool

   wait_timeout  How long before wait gives up, in seconds.
        default: 300
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Milan Ilic (@ilicmilan)

[1mEXAMPLES:[0m
- name: Instantiate a new service
  community.general.one_service:
    template_id: 90
  register: result

- name: Print service properties
  ansible.builtin.debug:
    msg: result

- name: Instantiate a new service with specified service_name, service group and mode
  community.general.one_service:
    template_name: 'app1_template'
    service_name: 'app1'
    group_id: 1
    mode: '660'

- name: Instantiate a new service with template_id and pass custom_attrs dict
  community.general.one_service:
    template_id: 90
    custom_attrs:
      public_network_id: 21
      private_network_id: 26

- name: Instantiate a new service 'foo' if the service doesn't already exist, otherwise do nothing
  community.general.one_service:
    template_id: 53
    service_name: 'foo'
    unique: true

- name: Delete a service by ID
  community.general.one_service:
    service_id: 153
    state: absent

- name: Get service info
  community.general.one_service:
    service_id: 153
  register: service_info

- name: Change service owner, group and mode
  community.general.one_service:
    service_name: 'app2'
    owner_id: 34
    group_id: 113
    mode: '600'

- name: Instantiate service and wait for it to become RUNNING
  community.general.one_service:
    template_id: 43
    service_name: 'foo1'

- name: Wait service to become RUNNING
  community.general.one_service:
    service_id: 112
    wait: true

- name: Change role cardinality
  community.general.one_service:
    service_id: 153
    role: bar
    cardinality: 5

- name: Change role cardinality and wait for it to be applied
  community.general.one_service:
    service_id: 112
    role: foo
    cardinality: 7
    wait: true

[1mRETURN VALUES:[0m

   group_id  Service's group ID.
        returned: success
        sample: 1
        type: int

   group_name  Service's group name.
        returned: success
        sample: one-users
        type: str

   mode    Service's mode.
        returned: success
        sample: 660
        type: int

   owner_id  Service's owner ID.
        returned: success
        sample: 143
        type: int

   owner_name  Service's owner name.
        returned: success
        sample: ansible-test
        type: str

   roles   List of dictionaries of roles, each role is described by
           name, cardinality, state and nodes IDs.
        returned: success
        sample: [{cardinality: 1, ids: [123, 456], name: foo, state: RUNNING}, {cardinality: 2, ids: [
              452, 567, 746], name: bar, state: RUNNING}]
        type: list

   service_id  Service ID.
        returned: success
        sample: 153
        type: int

   service_name  Service name.
        returned: success
        sample: app1
        type: str

   state   State of service instance.
        returned: success
        sample: RUNNING
        type: str

