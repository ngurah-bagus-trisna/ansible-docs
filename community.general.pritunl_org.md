> MODULE [1mcommunity.general.pritunl_org[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pritunl_org.py)

  A module to manage Pritunl organizations using the Pritunl API.

[1mOPTIONS[0m (red indicates it is required):

   force   If `force' is `true' and `state' is `absent', the module
           will delete the organization, no matter if it contains
           users or not. By default `force' is `false', which will
           cause the module to fail the deletion of the organization
           when it contains users.
        default: false
        type: bool

   [1mname[0m    The name of the organization to manage in Pritunl.
        aliases: [org]
        type: str

   [1mpritunl_api_secret[0m  API Secret found in Administrators > USERNAME >
                       API Secret.
        type: str

   [1mpritunl_api_token[0m  API Token of a Pritunl admin user.
                      It needs to be enabled in Administrators >
                      USERNAME > Enable Token Authentication.
        type: str

   [1mpritunl_url[0m  URL and port of the Pritunl server on which the API is
                enabled.
        type: str

   state   If `present', the module adds organization `name' to
           Pritunl. If `absent', attempt to delete the organization
           from Pritunl (please read about `force' usage).
        choices: [present, absent]
        default: present
        type: str

   validate_certs  If certificates should be validated or not.
                   This should never be set to `false', except if you
                   are very sure that your connection to the server
                   can not be subject to a Man In The Middle attack.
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

[1mAUTHOR[0m: Florian Dambrine (@Lowess)

[1mEXAMPLES:[0m
- name: Ensure the organization named MyOrg exists
  community.general.pritunl_org:
    state: present
    name: MyOrg

- name: Ensure the organization named MyOrg does not exist
  community.general.pritunl_org:
    state: absent
    name: MyOrg

[1mRETURN VALUES:[0m

   response  JSON representation of a Pritunl Organization.
        returned: success
        sample:
          auth_api: false
          auth_secret: null
          auth_token: null
          id: csftwlu6uhralzi2dpmhekz3
          name: Foo
          user_count: 0
        type: dict

