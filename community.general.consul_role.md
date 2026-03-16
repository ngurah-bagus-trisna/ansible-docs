> MODULE [1mcommunity.general.consul_role[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_role.py)

  Allows the addition, modification and deletion of roles in a Consul
  cluster using the agent. For more details on using and configuring
  ACLs, see https://www.consul.io/docs/guides/acl.html.

[1mOPTIONS[0m (red indicates it is required):

   ca_path  The CA bundle to use for https connections.
        default: null
        type: str

   description  Description of the role.
                If not specified, the assigned description will not be
                changed.
        default: null
        type: str

   host    Host of the Consul agent.
        default: localhost
        type: str

   [1mname[0m    A name used to identify the role.
        type: str

   node_identities  List of node identities to attach to the role.
                    If not specified, any node identities currently
                    assigned will not be changed.
                    If the parameter is an empty array (`[]'), any
                    node identities assigned will be unassigned.
        default: null
        elements: dict
        type: list
        suboptions:

           [1mdatacenter[0m  The nodes datacenter.
                       This will result in effective policy only being
                       valid in this datacenter.
          type: str

           [1mnode_name[0m  The name of the node.
                      Must not be longer than 256 characters, must
                      start and end with a lowercase alphanumeric
                      character.
                      May only contain lowercase alphanumeric
                      characters as well as `-' and `_'.
                      This suboption has been renamed from
                      `node_identities[].name' to
                      `node_identities[].node_name' in
                      community.general 8.3.0. The old name can still
                      be used.
          aliases: [name]
          type: str

   policies  List of policies to attach to the role. Each policy is a
             dict.
             If the parameter is left blank, any policies currently
             assigned will not be changed.
             Any empty array (`[]') will clear any policies previously
             set.
        default: null
        elements: dict
        type: list
        suboptions:

           id  The ID of the policy to attach to this role; see
               community.general.consul_policy for more info.
               Either this or `policies[].name' must be specified.
          default: null
          type: str

           name  The name of the policy to attach to this role; see
                 community.general.consul_policy for more info.
                 Either this or `policies[].id' must be specified.
          default: null
          type: str

   port    The port on which the consul agent is running.
        default: 8500
        type: int

   scheme  The protocol scheme on which the Consul agent is running.
           Defaults to `http' and can be set to `https' for secure
           connections.
        default: http
        type: str

   service_identities  List of service identities to attach to the
                       role.
                       If not specified, any service identities
                       currently assigned will not be changed.
                       If the parameter is an empty array (`[]'), any
                       node identities assigned will be unassigned.
        default: null
        elements: dict
        type: list
        suboptions:

           datacenters  The datacenters the policies will be
                        effective.
                        This will result in effective policy only
                        being valid in this datacenter.
                        If an empty array (`[]') is specified, the
                        policies will valid in all datacenters.
                        Including those which do not yet exist but may
                        in the future.
          default: null
          elements: str
          type: list

           [1mservice_name[0m  The name of the node.
                         Must not be longer than 256 characters, must
                         start and end with a lowercase alphanumeric
                         character.
                         May only contain lowercase alphanumeric
                         characters as well as `-' and `_'.
                         This suboption has been renamed from
                         `service_identities[].name' to
                         `service_identities[].service_name' in
                         community.general 8.3.0. The old name can
                         still be used.
          aliases: [name]
          type: str

   state   Whether the role should be present or absent.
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
        version_added: 8.3.0
        version_added_collection: community.general

        [4maction_group:[0m
        description: Use `group/community.general.consul' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.consul
        support: full
        version_added: 8.3.0
        version_added_collection: community.general

[1mAUTHOR[0m: Håkon Lerring (@Hakon)

[1mEXAMPLES:[0m
- name: Create a role with 2 policies
  community.general.consul_role:
    host: consul1.example.com
    token: some_management_acl
    name: foo-role
    policies:
      - id: 783beef3-783f-f41f-7422-7087dc272765
      - name: "policy-1"

- name: Create a role with service identity
  community.general.consul_role:
    host: consul1.example.com
    token: some_management_acl
    name: foo-role-2
    service_identities:
      - name: web
        datacenters:
          - dc1

- name: Create a role with node identity
  community.general.consul_role:
    host: consul1.example.com
    token: some_management_acl
    name: foo-role-3
    node_identities:
      - name: node-1
        datacenter: dc2

- name: Remove a role
  community.general.consul_role:
    host: consul1.example.com
    token: some_management_acl
    name: foo-role-3
    state: absent

[1mRETURN VALUES:[0m

   operation  The operation performed on the role.
        returned: changed
        sample: update
        type: str

   role    The role object.
        returned: success
        sample:
          CreateIndex: 39
          Description: ''
          Hash: Trt0QJtxVEfvTTIcdTUbIJRr6Dsi6E4EcwSFxx9tCYM=
          ID: 9a300b8d-48db-b720-8544-a37c0f5dafb5
          ModifyIndex: 39
          Name: foo-role
          Policies:
          - ID: b1a00172-d7a1-0e66-a12e-7a4045c4b774
            Name: foo-access
        type: dict

