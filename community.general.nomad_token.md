> MODULE [1mcommunity.general.nomad_token[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/nomad_token.py)

  This module allows to create Bootstrap tokens, create ACL tokens,
  update ACL tokens, and delete ACL tokens.

[1mOPTIONS[0m (red indicates it is required):

   client_cert  Path of certificate for TLS/SSL.
        default: null
        type: path

   client_key  Path of certificate's private key for TLS/SSL.
        default: null
        type: path

   global_replicated  Indicates whether or not the token was created
                      with the `--global'.
        default: false
        type: bool

   [1mhost[0m    FQDN of Nomad server.
        type: str

   name    Name of ACL token to create.
        default: null
        type: str

   namespace  Namespace for Nomad.
        default: null
        type: str

   policies  A list of the policies assigned to the token.
        default: []
        elements: str
        type: list

   port    Port of Nomad server.
        default: 4646
        type: int

   [1mstate[0m   Create or remove ACL token.
        choices: [present, absent]
        type: str

   timeout  Timeout (in seconds) for the request to Nomad.
        default: 5
        type: int

   token   ACL token for authentication.
        default: null
        type: str

   token_type  The type of the token can be `client', `management', or
               `bootstrap'.
        choices: [client, management, bootstrap]
        default: client
        type: str

   use_ssl  Use TLS/SSL connection.
        default: true
        type: bool

   validate_certs  Enable TLS/SSL certificate validation.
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

[1mSEE ALSO:[0m
      * Nomad ACL documentation
           Complete documentation for Nomad API ACL.
           https://developer.hashicorp.com/nomad/api-docs/acl/tokens

[1mREQUIREMENTS:[0m  python-nomad


[1mAUTHOR[0m: Pedro Nascimento (@apecnascimento)

[1mEXAMPLES:[0m
- name: Create boostrap token
  community.general.nomad_token:
    host: localhost
    token_type: bootstrap
    state: present

- name: Create ACL token
  community.general.nomad_token:
    host: localhost
    name: "Dev token"
    token_type: client
    policies:
      - readonly
    global_replicated: false
    state: absent

- name: Update ACL token Dev token
  community.general.nomad_token:
    host: localhost
    name: "Dev token"
    token_type: client
    policies:
      - readonly
      - devpolicy
    global_replicated: false
    state: absent

- name: Delete ACL token
  community.general.nomad_token:
    host: localhost
    name: "Dev token"
    state: absent

[1mRETURN VALUES:[0m

   result  Result returned by nomad.
        returned: always
        sample:
          accessor_id: 0d01c55f-8d63-f832-04ff-1866d4eb594e
          create_index: 14
          create_time: '2023-11-12T18:48:34.248857001Z'
          expiration_time: null
          expiration_ttl: ''
          global: true
          hash: eSn8H8RVqh8As8WQNnC2vlBRqXy6DECogc5umzX0P30=
          modify_index: 836
          name: devs
          policies:
          - readonly
          roles: null
          secret_id: 12e878ab-e1f6-e103-b4c4-3b5173bb4cea
          type: client
        type: dict

