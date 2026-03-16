> MODULE [1mcommunity.general.consul_acl_bootstrap[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_acl_bootstrap.py)

  Allows bootstrapping of ACLs in a Consul cluster, see
  https://developer.hashicorp.com/consul/api-docs/acl#bootstrap-acls
  for details.

[1mOPTIONS[0m (red indicates it is required):

   bootstrap_secret  The secret to be used as secret ID for the
                     initial token.
                     Needs to be an UUID.
        default: null
        type: str

   ca_path  The CA bundle to use for https connections.
        default: null
        type: str

   host    Host of the Consul agent.
        default: localhost
        type: str

   port    The port on which the consul agent is running.
        default: 8500
        type: int

   scheme  The protocol scheme on which the Consul agent is running.
           Defaults to `http' and can be set to `https' for secure
           connections.
        default: http
        type: str

   state   Whether the token should be present or absent.
        choices: [present, bootstrapped]
        default: present
        type: str

   validate_certs  Whether to verify the TLS certificate of the Consul
                   agent.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Florian Apolloner (@apollo13)

[1mEXAMPLES:[0m
- name: Bootstrap the ACL system
  community.general.consul_acl_bootstrap:
    bootstrap_secret: 22eaeed1-bdbd-4651-724e-42ae6c43e387

[1mRETURN VALUES:[0m

   result  The bootstrap result as returned by the Consul HTTP API.
           [1mNote:[0m If `bootstrap_secret' has been specified the
           `SecretID' and `ID' will not contain the secret but
           `VALUE_SPECIFIED_IN_NO_LOG_PARAMETER'. If you pass
           `bootstrap_secret', make sure your playbook/role does not
           depend on this return value!
        returned: changed
        sample:
          AccessorID: 834a5881-10a9-a45b-f63c-490e28743557
          CreateIndex: 25
          CreateTime: '2024-01-21T20:26:27.114612038+01:00'
          Description: Bootstrap Token (Global Management)
          Hash: X2AgaFhnQGRhSSF/h0m6qpX1wj/HJWbyXcxkEM/5GrY=
          ID: VALUE_SPECIFIED_IN_NO_LOG_PARAMETER
          Local: false
          ModifyIndex: 25
          Policies:
          - ID: 00000000-0000-0000-0000-000000000001
            Name: global-management
          SecretID: VALUE_SPECIFIED_IN_NO_LOG_PARAMETER
        type: dict

