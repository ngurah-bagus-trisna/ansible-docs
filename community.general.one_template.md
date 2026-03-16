> MODULE [1mcommunity.general.one_template[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/one_template.py)

  Manages OpenNebula templates.

[1mOPTIONS[0m (red indicates it is required):

   api_password  The password or token for XMLRPC authentication.
                 If not specified then the value of the `ONE_PASSWORD'
                 environment variable, if any, is used.
        aliases: [api_token]
        default: null
        type: str

   api_url  The ENDPOINT URL of the XMLRPC server.
            If not specified then the value of the `ONE_URL'
            environment variable, if any, is used.
        aliases: [api_endpoint]
        default: null
        type: str

   api_username  The name of the user for XMLRPC authentication.
                 If not specified then the value of the `ONE_USERNAME'
                 environment variable, if any, is used.
        default: null
        type: str

   filter  `user_primary_group' - Resources belonging to the user's
           primary group.
           `user' - Resources belonging to the user.
           `all' - All resources.
           `user_groups' - Resources belonging to the user and any of
           his groups.
        choices: [user_primary_group, user, all, user_groups]
        default: user
        type: str

   id      A `id' of the template you would like to manage. If not set
           then a new template will be created with the given `name'.
        default: null
        type: int

   name    A `name' of the template you would like to manage. If a
           template with the given name does not exist it will be
           created, otherwise it will be managed by this module.
        default: null
        type: str

   state   `present' - state that is used to manage the template.
           `absent' - delete the template.
        choices: [present, absent]
        default: present
        type: str

   template  A string containing the template contents.
        default: null
        type: str

   validate_certs  Whether to validate the TLS/SSL certificates or
                   not.
                   This parameter is ignored if `PYTHONHTTPSVERIFY'
                   environment variable is used.
        default: true
        type: bool

   wait_timeout  Time to wait for the desired state to be reached
                 before timeout, in seconds.
        default: 300
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - Note that check mode always returns `changed=true' for existing templates, even
          if the template would not actually change.
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  pyone


[1mAUTHOR[0m: Jyrki Gadinger (@nilsding)

[1mEXAMPLES:[0m
- name: Fetch the TEMPLATE by id
  community.general.one_template:
    id: 6459
  register: result

- name: Print the TEMPLATE properties
  ansible.builtin.debug:
    var: result

- name: Fetch the TEMPLATE by name
  community.general.one_template:
    name: tf-prd-users-workerredis-p6379a
  register: result

- name: Create a new or update an existing TEMPLATE
  community.general.one_template:
    name: generic-opensuse
    template: |
      CONTEXT = [
        HOSTNAME = "generic-opensuse"
      ]
      CPU = "1"
      CUSTOM_ATTRIBUTE = ""
      DISK = [
        CACHE = "writeback",
        DEV_PREFIX = "sd",
        DISCARD = "unmap",
        IMAGE = "opensuse-leap-15.2",
        IMAGE_UNAME = "oneadmin",
        IO = "threads",
        SIZE = "" ]
      MEMORY = "2048"
      NIC = [
        MODEL = "virtio",
        NETWORK = "testnet",
        NETWORK_UNAME = "oneadmin" ]
      OS = [
        ARCH = "x86_64",
        BOOT = "disk0" ]
      SCHED_REQUIREMENTS = "CLUSTER_ID=\\"100\\""
      VCPU = "2"

- name: Delete the TEMPLATE by id
  community.general.one_template:
    id: 6459
    state: absent

[1mRETURN VALUES:[0m

   group_id  Template's group ID.
        returned: when `state=present'
        sample: 1
        type: int

   group_name  Template's group name.
        returned: when `state=present'
        sample: one-users
        type: str

   id      Template ID.
        returned: when `state=present'
        sample: 153
        type: int

   name    Template name.
        returned: when `state=present'
        sample: app1
        type: str

   owner_id  Template's owner ID.
        returned: when `state=present'
        sample: 143
        type: int

   owner_name  Template's owner name.
        returned: when `state=present'
        sample: ansible-test
        type: str

   template  The parsed template.
        returned: when `state=present'
        type: dict

