> MODULE [1mcommunity.general.manageiq_group[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/manageiq_group.py)

  The manageiq_group module supports adding, updating and deleting
  groups in ManageIQ.

[1mOPTIONS[0m (red indicates it is required):

   belongsto_filters  A list of strings with a reference to the
                      allowed host, cluster or folder.
        default: null
        elements: str
        type: list

   belongsto_filters_merge_mode  In merge mode existing settings are
                                 merged with the supplied
                                 `belongsto_filters'.
                                 In replace mode current values are
                                 replaced with the supplied
                                 `belongsto_filters'.
        choices: [merge, replace]
        default: replace
        type: str

   [1mdescription[0m  The group description.
        type: str

   managed_filters  The tag values per category.
        default: null
        type: dict

   managed_filters_merge_mode  In merge mode existing categories are
                               kept or updated, new categories are
                               added.
                               In replace mode all categories will be
                               replaced with the supplied
                               `managed_filters'.
        choices: [merge, replace]
        default: replace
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

   role    The the group role name.
           The `role_id' has precedence over the `role' when supplied.
        default: null
        type: str

   role_id  The the group role ID.
        default: null
        type: int

   state   `absent' - group should not exist,
           `present' - group should exist.
        choices: [absent, present]
        default: present
        type: str

   tenant  The tenant for the group identified by the tenant name.
           The `tenant_id' has precedence over the `tenant' when
           supplied.
           Tenant names are case sensitive.
        default: null
        type: str

   tenant_id  The tenant for the group identified by the tenant ID.
        default: null
        type: int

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
- name: Create a group in ManageIQ with the role EvmRole-user and tenant 'my_tenant'
  community.general.manageiq_group:
    description: 'MyGroup-user'
    role: 'EvmRole-user'
    tenant: 'my_tenant'
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name: Create a group in ManageIQ with the role EvmRole-user and tenant with tenant_id 4
  community.general.manageiq_group:
    description: 'MyGroup-user'
    role: 'EvmRole-user'
    tenant_id: 4
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name:
    - Create or update a group in ManageIQ with the role EvmRole-user and tenant my_tenant.
    - Apply 3 prov_max_cpu and 2 department tags to the group.
    - Limit access to a cluster for the group.
  community.general.manageiq_group:
    description: 'MyGroup-user'
    role: 'EvmRole-user'
    tenant: my_tenant
    managed_filters:
      prov_max_cpu:
        - '1'
        - '2'
        - '4'
      department:
        - defense
        - engineering
    managed_filters_merge_mode: replace
    belongsto_filters:
      - "/belongsto/ExtManagementSystem|ProviderName/EmsFolder|Datacenters/EmsFolder|dc_name/EmsFolder|host/EmsCluster|Cluster name"
    belongsto_filters_merge_mode: merge
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name: Delete a group in ManageIQ
  community.general.manageiq_group:
    state: 'absent'
    description: 'MyGroup-user'
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'

- name: Delete a group in ManageIQ using a token
  community.general.manageiq_group:
    state: 'absent'
    description: 'MyGroup-user'
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      token: 'sometoken'

[1mRETURN VALUES:[0m

   group   The group.
        returned: success
        type: complex
        contains:

           belongsto_filters  A list of strings with a reference to
                              the allowed host, cluster or folder.
          returned: success
          type: list

           created_on  Group creation date.
          returned: success
          sample: '2018-08-12T08:37:55+00:00'
          type: str

           description  The group description.
          returned: success
          type: str

           group_type  The group type, system or user.
          returned: success
          type: str

           id  The group ID.
          returned: success
          type: int

           managed_filters  The tag values per category.
          returned: success
          type: dict

           role  The group role name.
          returned: success
          type: str

           tenant  The group tenant name.
          returned: success
          type: str

           updated_on  Group update date.
          returned: success
          sample: '2018-08-12T08:37:55+00:00'
          type: int

