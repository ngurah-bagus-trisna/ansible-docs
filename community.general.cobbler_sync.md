> MODULE [1mcommunity.general.cobbler_sync[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/cobbler_sync.py)

  Sync Cobbler to commit changes.

[1mOPTIONS[0m (red indicates it is required):

   host    The name or IP address of the Cobbler system.
        default: 127.0.0.1
        type: str

   password  The password to log in to Cobbler.
        default: null
        type: str

   port    Port number to be used for REST connection.
           The default value depends on parameter `use_ssl'.
        default: null
        type: int

   use_ssl  If `false', an HTTP connection will be used instead of the
            default HTTPS connection.
        default: true
        type: bool

   username  The username to log in to Cobbler.
        default: cobbler
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only set to `false' when used on
                   personally controlled sites using self-signed
                   certificates.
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

[1mNOTES:[0m
      * Concurrently syncing Cobbler is bound to fail with weird
        errors.
      * On Python 2.7.8 and older (such as RHEL7) you may need
        to tweak the Python behaviour to disable certificate
        validation. More information at Certificate verification
        in Python standard library HTTP clients
        <https://access.redhat.com/articles/2039753>.

[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Commit Cobbler changes
  community.general.cobbler_sync:
    host: cobbler01
    username: cobbler
    password: MySuperSecureP4sswOrd
  run_once: true
  delegate_to: localhost

