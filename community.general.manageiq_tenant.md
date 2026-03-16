> MODULE [1mcommunity.general.manageiq_tenant[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/manageiq_tenant.py)

  The manageiq_tenant module supports adding, updating and deleting
  tenants in ManageIQ.

[1mOPTIONS[0m (red indicates it is required):

   [1mdescription[0m  The tenant description.
        default: null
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

   [1mname[0m    The tenant name.
        default: null
        type: str

   parent  The name of the parent tenant. If not supplied and no
           `parent_id' is supplied the root tenant is used.
        default: null
        type: str

   parent_id  The ID of the parent tenant. If not supplied the root
              tenant is used.
              The `parent_id' takes president over `parent' when
              supplied.
        default: null
        type: int

   quotas  The tenant quotas.
           All parameters case sensitive.
           Valid attributes are:
           - `cpu_allocated' (int): use null to remove the quota.
           - `mem_allocated' (GB): use null to remove the quota.
           - `storage_allocated' (GB): use null to remove the quota.
           - `vms_allocated' (int): use null to remove the quota.
           - `templates_allocated' (int): use null to remove the
           quota.
        default: {}
        type: dict

   state   `absent' - tenant should not exist,
           `present' - tenant should be.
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

[1mREQUIREMENTS:[0m  manageiq-client, manageiq-client
        https://github.com/ManageIQ/manageiq-api-client-python/


[1mAUTHOR[0m: Evert Mulder (@evertmulder)

[1mEXAMPLES:[0m
- name: Update the root tenant in ManageIQ
  community.general.manageiq_tenant:
    name: 'My Company'
    description: 'My company name'
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name: Create a tenant in ManageIQ
  community.general.manageiq_tenant:
    name: 'Dep1'
    description: 'Manufacturing department'
    parent_id: 1
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name: Delete a tenant in ManageIQ
  community.general.manageiq_tenant:
    state: 'absent'
    name: 'Dep1'
    parent_id: 1
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name: Set tenant quota for cpu_allocated, mem_allocated, remove quota for vms_allocated
  community.general.manageiq_tenant:
    name: 'Dep1'
    parent_id: 1
    quotas:
      - cpu_allocated: 100
      - mem_allocated: 50
      - vms_allocated:
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!


- name: Delete a tenant in ManageIQ using a token
  community.general.manageiq_tenant:
    state: 'absent'
    name: 'Dep1'
    parent_id: 1
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      token: 'sometoken'
      validate_certs: false # only do this when you trust the network!

[1mRETURN VALUES:[0m

   tenant  The tenant.
        returned: success
        type: complex
        contains:

           description  The tenant description.
          returned: success
          type: str

           id  The tenant ID.
          returned: success
          type: int

           name  The tenant name.
          returned: success
          type: str

           parent_id  The ID of the parent tenant.
          returned: success
          type: int

           quotas  List of tenant quotas.
          returned: success
          sample:
            cpu_allocated: 100
            mem_allocated: 50
          type: list

