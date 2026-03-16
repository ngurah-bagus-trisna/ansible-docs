> MODULE [1mcommunity.general.consul_auth_method[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_auth_method.py)

  Allows the addition, modification and deletion of auth methods in a
  Consul cluster using the agent. For more details on using and
  configuring ACLs, see https://www.consul.io/docs/guides/acl.html.

[1mOPTIONS[0m (red indicates it is required):

   ca_path  The CA bundle to use for https connections.
        default: null
        type: str

   config  The raw configuration to use for the chosen auth method.
           Contents will vary depending upon the type chosen.
           Required when the auth method is created.
        default: null
        type: dict

   description  Free form human readable description of the auth
                method.
        default: null
        type: str

   display_name  An optional name to use instead of `name' when
                 displaying information about this auth method.
        default: null
        type: str

   host    Host of the Consul agent.
        default: localhost
        type: str

   max_token_ttl  This specifies the maximum life of any token created
                  by this auth method.
                  Can be specified in the form of `60s' or `5m' (that
                  is, 60 seconds or 5 minutes, respectively).
        default: null
        type: str

   [1mname[0m    Specifies a name for the ACL auth method.
           The name can contain alphanumeric characters, dashes `-',
           and underscores `_'.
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
        choices: [present, absent]
        default: present
        type: str

   token   The token to use for authorization.
        default: null
        type: str

   token_locality  Defines the kind of token that this auth method
                   should produce.
        choices: [local, global]
        default: null
        type: str

   type    The type of auth method being configured.
           This field is immutable.
           Required when the auth method is created.
        choices: [kubernetes, jwt, oidc, aws-iam]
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
- name: Create an auth method
  community.general.consul_auth_method:
    name: test
    type: jwt
    config:
      jwt_validation_pubkeys:
        - |
          -----BEGIN PUBLIC KEY-----
          MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAu1SU1LfVLPHCozMxH2Mo
          4lgOEePzNm0tRgeLezV6ffAt0gunVTLw7onLRnrq0/IzW7yWR7QkrmBL7jTKEn5u
          +qKhbwKfBstIs+bMY2Zkp18gnTxKLxoS2tFczGkPLPgizskuemMghRniWaoLcyeh
          kd3qqGElvW/VDL5AaWTg0nLVkjRo9z+40RQzuVaE8AkAFmxZzow3x+VJYKdjykkJ
          0iT9wCS0DRTXu269V264Vf/3jvredZiKRkgwlL9xNAwxXFg0x/XFw005UWVRIkdg
          cKWTjpBP2dPwVZ4WWC+9aGVd+Gyn1o0CLelf4rEjGoXbAAEgAqeGUxrcIlbjXfbc
          mwIDAQAB
          -----END PUBLIC KEY-----
    token: "{{ consul_management_token }}"

- name: Delete auth method
  community.general.consul_auth_method:
    name: test
    state: absent
    token: "{{ consul_management_token }}"

[1mRETURN VALUES:[0m

   auth_method  The auth method as returned by the Consul HTTP API.
        returned: always
        sample:
          Config:
            JWTValidationPubkeys:
            - '-----BEGIN PUBLIC KEY-----
        
              MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAu1SU1LfVLPHCozMxH2Mo
        
              4lgOEePzNm0tRgeLezV6ffAt0gunVTLw7onLRnrq0/IzW7yWR7QkrmBL7jTKEn5u
        
              +qKhbwKfBstIs+bMY2Zkp18gnTxKLxoS2tFczGkPLPgizskuemMghRniWaoLcyeh
        
              kd3qqGElvW/VDL5AaWTg0nLVkjRo9z+40RQzuVaE8AkAFmxZzow3x+VJYKdjykkJ
        
              0iT9wCS0DRTXu269V264Vf/3jvredZiKRkgwlL9xNAwxXFg0x/XFw005UWVRIkdg
        
              cKWTjpBP2dPwVZ4WWC+9aGVd+Gyn1o0CLelf4rEjGoXbAAEgAqeGUxrcIlbjXfbc
        
              mwIDAQAB
        
              -----END PUBLIC KEY-----'
          CreateIndex: 416
          ModifyIndex: 487
          Name: test
          Type: jwt
        type: dict

   operation  The operation performed.
        returned: changed
        sample: update
        type: str

