> MODULE [1mcommunity.general.consul_policy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_policy.py)

  Allows the addition, modification and deletion of policies in a
  Consul cluster using the agent. For more details on using and
  configuring ACLs, see https://www.consul.io/docs/guides/acl.html.

[1mOPTIONS[0m (red indicates it is required):

   ca_path  The CA bundle to use for https connections.
        default: null
        type: str

   description  Description of the policy.
        default: null
        type: str

   host    Host of the Consul agent.
        default: localhost
        type: str

   [1mname[0m    The name that should be associated with the policy, this is
           opaque to Consul.
        type: str

   port    The port on which the consul agent is running.
        default: 8500
        type: int

   rules   Rule document that should be associated with the current
           policy.
        default: null
        type: str

   scheme  The protocol scheme on which the Consul agent is running.
           Defaults to `http' and can be set to `https' for secure
           connections.
        default: http
        type: str

   state   Whether the policy should be present or absent.
        choices: [present, absent]
        default: present
        type: str

   token   The token to use for authorization.
        default: null
        type: str

   valid_datacenters  Valid datacenters for the policy. All if list is
                      empty.
        default: null
        elements: str
        type: list

   validate_certs  Whether to verify the TLS certificate of the Consul
                   agent.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full
        version_added: 8.3.0
        version_added_collection: community.general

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
- name: Create a policy with rules
  community.general.consul_policy:
    host: consul1.example.com
    token: some_management_acl
    name: foo-access
    rules: |
      key "foo" {
          policy = "read"
      }
      key "private/foo" {
          policy = "deny"
      }

- name: Update the rules associated to a policy
  community.general.consul_policy:
    host: consul1.example.com
    token: some_management_acl
    name: foo-access
    rules: |
      key "foo" {
          policy = "read"
      }
      key "private/foo" {
          policy = "deny"
      }
      event "bbq" {
          policy = "write"
      }

- name: Remove a policy
  community.general.consul_policy:
    host: consul1.example.com
    token: some_management_acl
    name: foo-access
    state: absent

[1mRETURN VALUES:[0m

   operation  The operation performed.
        returned: changed
        sample: update
        type: str

   policy  The policy as returned by the Consul HTTP API.
        returned: always
        sample:
          CreateIndex: 632
          Description: Testing
          Hash: rj5PeDHddHslkpW7Ij4OD6N4bbSXiecXFmiw2SYXg2A=
          Name: foo-access
          Rules: "key \"foo\" {\n    policy = \"read\"\n}\nkey \"private/foo\" {\n    policy
            = \"deny\"\n}"
        type: dict

