> MODULE [1mcommunity.general.rundeck_acl_policy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/rundeck_acl_policy.py)

  Create, update and remove Rundeck ACL policies through HTTP API.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_token[0m  Sets the token to authenticate against Rundeck API.
        aliases: [token]
        type: str

   api_version  Rundeck API version to be used.
                API version must be at least 14.
        default: 39
        type: int

   client_cert  PEM formatted certificate chain file to be used for
                SSL client authentication.
                This file can also include the key as well, and if the
                key is included, `client_key' is not required.
        default: null
        type: path

   client_key  PEM formatted file that contains your private key to be
               used for SSL client authentication.
               If `client_cert' contains both the certificate and key,
               this option is not required.
        default: null
        type: path

   force   If `yes' do not get a cached copy.
        default: false
        type: bool

   force_basic_auth  Credentials specified with `url_username' and
                     `url_password' should be passed in HTTP Header.
        default: false
        type: bool

   http_agent  Header to identify as, generally appears in web server
               logs.
        default: ansible-httpget
        type: str

   [1mname[0m    Sets the project name.
        type: str

   policy  Sets the ACL policy content.
           ACL policy content is a YAML object as described in
           http://rundeck.org/docs/man5/aclpolicy.html.
           It can be a YAML string or a pure Ansible inventory YAML
           object.
        default: null
        type: str

   project  Sets the project which receive the ACL policy.
            If unset, it is a system ACL policy.
        default: null
        type: str

   state   Create or remove Rundeck project.
        choices: [present, absent]
        default: present
        type: str

   [1murl[0m     HTTP, HTTPS, or FTP URL in the form
           (http|https|ftp)://[user[:pass]]@host.domain[:port]/path
        type: str

   url_password  The password for use in HTTP basic authentication.
                 If the `url_username' parameter is not specified, the
                 `url_password' parameter will not be used.
        default: null
        type: str

   url_username  The username for use in HTTP basic authentication.
                 This parameter can be used without `url_password' for
                 sites that allow empty passwords.
        default: null
        type: str

   use_gssapi  Use GSSAPI to perform the authentication, typically
               this is for Kerberos or Kerberos through Negotiate
               authentication.
               Requires the Python library gssapi
               <https://github.com/pythongssapi/python-gssapi> to be
               installed.
               Credentials for GSSAPI can be specified with
               `url_username'/`url_password' or with the GSSAPI env
               var `KRB5CCNAME' that specified a custom Kerberos
               credential cache.
               NTLM authentication is [1mnot[0m supported even if
               the GSSAPI mech for NTLM has been installed.
        default: false
        type: bool

   use_proxy  If `no', it will not use a proxy, even if one is defined
              in an environment variable on the target hosts.
        default: true
        type: bool

   validate_certs  If `no', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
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
        support: none

[1mAUTHOR[0m: Loic Blot (@nerzhul)

[1mEXAMPLES:[0m
- name: Create or update a rundeck ACL policy in project Ansible
  community.general.rundeck_acl_policy:
    name: "Project_01"
    api_version: 18
    url: "https://rundeck.example.org"
    token: "mytoken"
    state: present
    project: "Ansible"
    policy:
      description: "my policy"
      context:
        application: rundeck
      for:
        project:
          - allow: read
      by:
        group: "build"

- name: Remove a rundeck system policy
  community.general.rundeck_acl_policy:
    name: "Project_01"
    url: "https://rundeck.example.org"
    token: "mytoken"
    state: absent

[1mRETURN VALUES:[0m

   after   Dictionary containing ACL policy information after
           modification.
        returned: success
        type: dict

   before  Dictionary containing ACL policy information before
           modification.
        returned: success
        type: dict

   rundeck_response  Rundeck response when a failure occurs.
        returned: failed
        type: str

