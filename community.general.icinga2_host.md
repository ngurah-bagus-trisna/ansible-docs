> MODULE [1mcommunity.general.icinga2_host[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/icinga2_host.py)

  Add or remove a host to Icinga2 through the API.
  See https://www.icinga.com/docs/icinga2/latest/doc/12-icinga2-api/.

[1mOPTIONS[0m (red indicates it is required):

   check_command  The command used to check if the host is alive.
        default: hostalive
        type: str

   client_cert  PEM formatted certificate chain file to be used for
                SSL client authentication. This file can also include
                the key as well, and if the key is included,
                `client_key' is not required.
        default: null
        type: path

   client_key  PEM formatted file that contains your private key to be
               used for SSL client authentication. If `client_cert'
               contains both the certificate and key, this option is
               not required.
        default: null
        type: path

   display_name  The name used to display the host.
                 If not specified, it defaults to the value of the
                 `name' parameter.
        default: null
        type: str

   force   If `yes' do not get a cached copy.
        default: false
        type: bool

   force_basic_auth  `httplib2', the library used by Ansible's HTTP
                     request code only sends authentication
                     information when a webservice responds to an
                     initial request with a 401 status. Since some
                     basic auth services do not properly send a 401,
                     logins will fail. This option forces the sending
                     of the Basic authentication header upon initial
                     request.
        default: false
        type: bool

   http_agent  Header to identify as, generally appears in web server
               logs.
        default: ansible-httpget
        type: str

   ip      The IP address of the host.
           This is no longer required since community.general 8.0.0.
        default: null
        type: str

   [1mname[0m    Name used to create / delete the host. This does not need
           to be the FQDN, but does needs to be unique.
        aliases: [host]
        type: str

   state   Apply feature state.
        choices: [present, absent]
        default: present
        type: str

   template  The template used to define the host.
             Template cannot be modified after object creation.
        default: null
        type: str

   url     HTTP, HTTPS, or FTP URL in the form
           `(http|https|ftp)://[user[:pass]]@host.domain[:port]/path'.
        default: null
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

   use_proxy  If `false', it will not use a proxy, even if one is
              defined in an environment variable on the target hosts.
        default: true
        type: bool

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: true
        type: bool

   variables  Dictionary of variables.
        default: null
        type: dict

   zone    The zone from where this host should be polled.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Jurgen Brand (@t794104)

[1mEXAMPLES:[0m
- name: Add host to icinga
  community.general.icinga2_host:
    url: "https://icinga2.example.com"
    url_username: "ansible"
    url_password: "a_secret"
    state: present
    name: "{{ ansible_fqdn }}"
    ip: "{{ ansible_default_ipv4.address }}"
    variables:
      foo: "bar"
  delegate_to: 127.0.0.1

[1mRETURN VALUES:[0m

   data    The data structure used for create, modify or delete of the
           host.
        returned: always
        type: dict

   name    The name used to create, modify or delete the host.
        returned: always
        type: str

