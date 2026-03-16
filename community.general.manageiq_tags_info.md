> MODULE [1mcommunity.general.manageiq_tags_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/manageiq_tags_info.py)

  This module supports retrieving resource tags from ManageIQ.

[1mOPTIONS[0m (red indicates it is required):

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

   resource_id  The ID of the resource at which tags will be
                controlled.
                Must be specified if `resource_name' is not set. Both
                options are mutually exclusive.
        default: null
        type: int

   resource_name  The name of the resource at which tags will be
                  controlled.
                  Must be specified if `resource_id' is not set. Both
                  options are mutually exclusive.
        default: null
        type: str

   [1mresource_type[0m  The relevant resource type in ManageIQ.
        choices: [provider, host, vm, blueprint, category, cluster, data store, group, resource pool,
          service, service template, template, tenant, user]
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

[1mREQUIREMENTS:[0m  manageiq-client
        https://github.com/ManageIQ/manageiq-api-client-python/


[1mAUTHOR[0m: Alexei Znamensky (@russoz)

[1mEXAMPLES:[0m
- name: List current tags for a provider in ManageIQ.
  community.general.manageiq_tags_info:
    resource_name: 'EngLab'
    resource_type: 'provider'
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
  register: result

[1mRETURN VALUES:[0m

   tags    List of tags associated with the resource.
        elements: dict
        returned: on success
        type: list

