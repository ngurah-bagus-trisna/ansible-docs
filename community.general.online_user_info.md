> MODULE [1mcommunity.general.online_user_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/online_user_info.py)

  Gather information about the user.

[1mOPTIONS[0m (red indicates it is required):

   api_timeout  HTTP timeout to Online API in seconds.
        aliases: [timeout]
        default: 30
        type: int

   [1mapi_token[0m  Online OAuth token.
        aliases: [oauth_token]
        type: str

   api_url  Online API URL.
        aliases: [base_url]
        default: https://api.online.net
        type: str

   validate_certs  Validate SSL certs of the Online API.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * Also see the API documentation on
        https://console.online.net/en/api/.
      * If `api_token' is not set within the module, the
        following environment variables can be used in
        decreasing order of precedence `ONLINE_TOKEN',
        `ONLINE_API_KEY', `ONLINE_OAUTH_TOKEN',
        `ONLINE_API_TOKEN'.
      * If one wants to use a different `api_url' one can also
        set the `ONLINE_API_URL' environment variable.

[1mAUTHOR[0m: Remy Leone (@remyleone)

[1mEXAMPLES:[0m
- name: Gather Online user info
  community.general.online_user_info:
  register: result

- ansible.builtin.debug:
    msg: "{{ result.online_user_info }}"

[1mRETURN VALUES:[0m

   online_user_info  Response from Online API.
                     For more details please refer to:
                     https://console.online.net/en/api/.
        returned: success
        sample:
          online_user_info:
            company: foobar LLC
            email: foobar@example.com
            first_name: foo
            id: 42
            last_name: bar
            login: foobar
        type: dict

