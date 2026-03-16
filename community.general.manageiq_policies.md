> MODULE [1mcommunity.general.manageiq_policies[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/manageiq_policies.py)

  The manageiq_policies module supports adding and deleting
  policy_profiles in ManageIQ.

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

   policy_profiles  List of dictionaries, each includes the
                    policy_profile `name' key.
                    Required if `state' is `present' or `absent'.
        default: null
        elements: dict
        type: list

   resource_id  The ID of the resource to which the profile should be
                [un]assigned.
                Must be specified if `resource_name' is not set. Both
                options are mutually exclusive.
        default: null
        type: int

   resource_name  The name of the resource to which the profile should
                  be [un]assigned.
                  Must be specified if `resource_id' is not set. Both
                  options are mutually exclusive.
        default: null
        type: str

   [1mresource_type[0m  The type of the resource to which the profile should
                  be [un]assigned.
        choices: [provider, host, vm, blueprint, category, cluster, data store, group, resource pool,
          service, service template, template, tenant, user]
        type: str

   state   `absent' - policy_profiles should not exist,
           `present' - policy_profiles should exist.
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


[1mAUTHOR[0m: Daniel Korn (@dkorn)

[1mEXAMPLES:[0m
- name: Assign new policy_profile for a provider in ManageIQ
  community.general.manageiq_policies:
    resource_name: 'EngLab'
    resource_type: 'provider'
    policy_profiles:
      - name: openscap profile
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

- name: Unassign a policy_profile for a provider in ManageIQ
  community.general.manageiq_policies:
    state: absent
    resource_name: 'EngLab'
    resource_type: 'provider'
    policy_profiles:
      - name: openscap profile
    manageiq_connection:
      url: 'http://127.0.0.1:3000'
      username: 'admin'
      password: 'smartvm'
      validate_certs: false # only do this when you trust the network!

[1mRETURN VALUES:[0m

   manageiq_policies  List current policy_profile and policies for a
                      provider in ManageIQ.
        returned: always
        sample:
          changed: false
          profiles:
          - policies:
            - active: true
              description: OpenSCAP
              name: openscap policy
            - active: true
              description: Analyse incoming container images
              name: analyse incoming container images
            - active: true
              description: Schedule compliance after smart state analysis
              name: schedule compliance after smart state analysis
            profile_description: OpenSCAP profile
            profile_name: openscap profile
        type: dict

