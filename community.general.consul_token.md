> MODULE [1mcommunity.general.consul_token[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_token.py)

  Allows the addition, modification and deletion of tokens in a Consul
  cluster using the agent. For more details on using and configuring
  ACLs, see https://www.consul.io/docs/guides/acl.html.

[1mOPTIONS[0m (red indicates it is required):

   accessor_id  Specifies a UUID to use as the token's Accessor ID. If
                not specified a UUID will be generated for this field.
        default: null
        type: str

   ca_path  The CA bundle to use for https connections.
        default: null
        type: str

   description  Free form human readable description of the token.
        default: null
        type: str

   expiration_ttl  This is a convenience field and if set will
                   initialize the `expiration_time'. Can be specified
                   in the form of `60s' or `5m' (that is, 60 seconds
                   or 5 minutes, respectively). Ingored when the token
                   is updated!
        default: null
        type: str

   host    Host of the Consul agent.
        default: localhost
        type: str

   local   If true, indicates that the token should not be replicated
           globally and instead be local to the current datacenter.
        default: null
        type: bool

   node_identities  List of node identities to attach to the token.
                    If not specified, any node identities currently
                    assigned will not be changed.
                    If the parameter is an empty array (`[]'), any
                    node identities assigned will be unassigned.
        default: null
        elements: dict
        type: list
        suboptions:

           [1mdatacenter[0m  The nodes datacenter.
                       This will result in effective token only being
                       valid in this datacenter.
          type: str

           [1mnode_name[0m  The name of the node.
                      Must not be longer than 256 characters, must
                      start and end with a lowercase alphanumeric
                      character.
                      May only contain lowercase alphanumeric
                      characters as well as `-' and `_'.
          type: str

   policies  List of policies to attach to the token. Each policy is a
             dict.
             If the parameter is left blank, any policies currently
             assigned will not be changed.
             Any empty array (`[]') will clear any policies previously
             set.
        default: null
        elements: dict
        type: list
        suboptions:

           id  The ID of the policy to attach to this token; see
               community.general.consul_policy for more info.
               Either this or `policies[].name' must be specified.
          default: null
          type: str

           name  The name of the policy to attach to this token; see
                 community.general.consul_policy for more info.
                 Either this or `policies[].id' must be specified.
          default: null
          type: str

   port    The port on which the consul agent is running.
        default: 8500
        type: int

   roles   List of roles to attach to the token. Each role is a dict.
           If the parameter is left blank, any roles currently
           assigned will not be changed.
           Any empty array (`[]') will clear any roles previously set.
        default: null
        elements: dict
        type: list
        suboptions:

           id  The ID of the role to attach to this token; see
               community.general.consul_role for more info.
               Either this or `roles[].name' must be specified.
          default: null
          type: str

           name  The name of the role to attach to this token; see
                 community.general.consul_role for more info.
                 Either this or `roles[].id' must be specified.
          default: null
          type: str

   scheme  The protocol scheme on which the Consul agent is running.
           Defaults to `http' and can be set to `https' for secure
           connections.
        default: http
        type: str

   secret_id  Specifies a UUID to use as the token's Secret ID. If not
              specified a UUID will be generated for this field.
        default: null
        type: str

   service_identities  List of service identities to attach to the
                       token.
                       If not specified, any service identities
                       currently assigned will not be changed.
                       If the parameter is an empty array (`[]'), any
                       node identities assigned will be unassigned.
        default: null
        elements: dict
        type: list
        suboptions:

           datacenters  The datacenters the token will be effective.
                        If an empty array (`[]') is specified, the
                        token will valid in all datacenters.
                        Including those which do not yet exist but may
                        in the future.
          default: null
          elements: str
          type: list

           [1mservice_name[0m  The name of the service.
                         Must not be longer than 256 characters, must
                         start and end with a lowercase alphanumeric
                         character.
                         May only contain lowercase alphanumeric
                         characters as well as `-' and `_'.
          type: str

   state   Whether the token should be present or absent.
        choices: [present, absent]
        default: present
        type: str

   templated_policies  The list of templated policies that should be
                       applied to the role.
        default: null
        elements: dict
        type: list
        suboptions:

           [1mtemplate_name[0m  The templated policy name.
          type: str

           template_variables  The templated policy variables.
                               Not all templated policies require
                               variables.
          default: null
          type: dict

   token   The token to use for authorization.
        default: null
        type: str

   validate_certs  Whether to verify the TLS certificate of the Consul
                   agent.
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
        details:
        - In check mode the diff will miss operational attributes.
        support: partial

        [4maction_group:[0m
        description: Use `group/community.general.consul' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.consul
        support: full
        version_added: 8.3.0
        version_added_collection: community.general

[1mAUTHOR[0m: Florian Apolloner (@apollo13)

[1mEXAMPLES:[0m
- name: Create / Update a token by accessor_id
  community.general.consul_token:
    state: present
    accessor_id: 07a7de84-c9c7-448a-99cc-beaf682efd21
    token: 8adddd91-0bd6-d41d-ae1a-3b49cfa9a0e8
    roles:
      - name: role1
      - name: role2
    service_identities:
      - service_name: service1
        datacenters: [dc1, dc2]
    node_identities:
      - node_name: node1
        datacenter: dc1
    expiration_ttl: 50m

- name: Delete a token
  community.general.consul_token:
    state: absent
    accessor_id: 07a7de84-c9c7-448a-99cc-beaf682efd21
    token: 8adddd91-0bd6-d41d-ae1a-3b49cfa9a0e8

[1mRETURN VALUES:[0m

   operation  The operation performed.
        returned: changed
        sample: update
        type: str

   token   The token as returned by the Consul HTTP API.
        returned: always
        sample:
          AccessorID: 07a7de84-c9c7-448a-99cc-beaf682efd21
          CreateIndex: 632
          CreateTime: '2024-01-14T21:53:01.402749174+01:00'
          Description: Testing
          Hash: rj5PeDHddHslkpW7Ij4OD6N4bbSXiecXFmiw2SYXg2A=
          Local: false
          ModifyIndex: 633
          SecretID: bd380fba-da17-7cee-8576-8d6427c6c930
          ServiceIdentities:
          - ServiceName: test
        type: dict

