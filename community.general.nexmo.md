> MODULE [1mcommunity.general.nexmo[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/nexmo.py)

  Send a SMS message using nexmo.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  Nexmo API Key.
        type: str

   [1mapi_secret[0m  Nexmo API Secret.
        type: str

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

   [1mdest[0m    Phone number(s) to send SMS message to.
        elements: int
        type: list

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

   [1mmsg[0m     Message to text to send. Messages longer than 160
           characters will be split into multiple messages.
        type: str

   [1msrc[0m     Nexmo Number to send from.
        type: int

   url     HTTP, HTTPS, or FTP URL in the form
           (http|https|ftp)://[user[:pass]]@host.domain[:port]/path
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

   use_proxy  If `no', it will not use a proxy, even if one is defined
              in an environment variable on the target hosts.
        default: true
        type: bool

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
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

[1mAUTHOR[0m: Matt Martz (@sivel)

[1mEXAMPLES:[0m
- name: Send notification message via Nexmo
  community.general.nexmo:
    api_key: 640c8a53
    api_secret: 0ce239a6
    src: 12345678901
    dest:
      - 10987654321
      - 16789012345
    msg: '{{ inventory_hostname }} completed'
  delegate_to: localhost

