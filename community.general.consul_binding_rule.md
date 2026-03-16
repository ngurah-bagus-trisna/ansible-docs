> MODULE [1mcommunity.general.consul_binding_rule[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_binding_rule.py)

  Allows the addition, modification and deletion of binding rules in a
  Consul cluster using the agent. For more details on using and
  configuring binding rules, see
  https://developer.hashicorp.com/consul/api-docs/acl/binding-rules.

[1mOPTIONS[0m (red indicates it is required):

   [1mauth_method[0m  The name of the auth method that this rule applies to.
        type: str

   bind_name  The name to bind to a token at login-time.
              What it binds to can be adjusted with different values
              of the `bind_type' parameter.
        default: null
        type: str

   bind_type  Specifies the way the binding rule affects a token
              created at login.
        choices: [service, node, role, templated-policy]
        default: null
        type: str

   bind_vars  Specifies the templated policy variables when
              `bind_type' is set to `templated-policy'.
        default: null
        type: dict

   ca_path  The CA bundle to use for https connections.
        default: null
        type: str

   description  Free form human readable description of the binding
                rule.
        default: null
        type: str

   host    Host of the Consul agent.
        default: localhost
        type: str

   [1mname[0m    Specifies a name for the binding rule.
           Note: This is used to identify the binding rule. But since
           the API does not support a name, it is prefixed to the
           description.
        type: str

   port    The port on which the consul agent is running.
        default: 8500
        type: int

   scheme  The protocol scheme on which the Consul agent is running.
           Defaults to `http' and can be set to `https' for secure
           connections.
        default: http
        type: str

   selector  Specifies the expression used to match this rule against
             valid identities returned from an auth method validation.
             If empty this binding rule matches all valid identities
             returned from the auth method.
        default: null
        type: str

   state   Whether the binding rule should be present or absent.
        choices: [present, absent]
        default: present
        type: str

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

[1mAUTHOR[0m: Florian Apolloner (@apollo13)

[1mEXAMPLES:[0m
- name: Create a binding rule
  community.general.consul_binding_rule:
    name: my_name
    description: example rule
    auth_method: minikube
    bind_type: service
    bind_name: "{{ serviceaccount.name }}"
    token: "{{ consul_management_token }}"

- name: Remove a binding rule
  community.general.consul_binding_rule:
    name: my_name
    auth_method: minikube
    state: absent

[1mRETURN VALUES:[0m

   binding_rule  The binding rule as returned by the Consul HTTP API.
        returned: always
        sample:
          AuthMethod: minikube
          BindName: '{{ serviceaccount.name }}'
          BindType: service
          CreateIndex: 30
          Description: 'my_name: example rule'
          ID: 59c8a237-e481-4239-9202-45f117950c5f
          ModifyIndex: 33
          Selector: serviceaccount.namespace==default
        type: dict

   operation  The operation performed.
        returned: changed
        sample: update
        type: str

