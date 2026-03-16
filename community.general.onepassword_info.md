> MODULE [1mcommunity.general.onepassword_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/onepassword_info.py)

  community.general.onepassword_info wraps the `op' command line
  utility to fetch data about one or more 1Password items.
  A fatal error occurs if any of the items being searched for can not
  be found.
  Recommend using with the `no_log' option to avoid logging the values
  of the secrets being retrieved.

[1mOPTIONS[0m (red indicates it is required):

   auto_login  A dictionary containing authentication details. If this
               is set, community.general.onepassword_info will attempt
               to sign in to 1Password automatically.
               Without this option, you must have already logged in
               using the 1Password CLI before running Ansible.
               It is [1mhighly[0m recommended to store 1Password
               credentials in an Ansible Vault. Ensure that the key
               used to encrypt the Ansible Vault is equal to or
               greater in strength than the 1Password master password.
        default: null
        type: dict
        suboptions:

           [1mmaster_password[0m  The master password for your subdomain.
                            This is always required when specifying
                            `auto_login'.
          type: str

           secret_key  The secret key for your subdomain.
                       Only required for initial sign in.
          default: null
          type: str

           subdomain  1Password subdomain name
                      (`subdomain'.1password.com).
                      If this is not specified, the most recent
                      subdomain will be used.
          default: null
          type: str

           username  1Password username.
                     Only required for initial sign in.
          default: null
          type: str

   cli_path  Used to specify the exact path to the `op' command line
             interface.
        default: op
        type: path

   [1msearch_terms[0m  A list of one or more search terms.
                 Each search term can either be a simple string or it
                 can be a dictionary for more control.
                 When passing a simple string, `search_terms[].field'
                 is assumed to be `password'.
                 When passing a dictionary, the following fields are
                 available.
        elements: dict
        type: list
        suboptions:

           field  The name of the field to search for within this item
                  (optional, defaults to `password', or `document' if
                  the item has an attachment).
          default: null
          type: str

           name  The name of the 1Password item to search for
                 (required).
          default: null
          type: str

           section  The name of a section within this item containing
                    the specified field (optional, will search all
                    sections if not specified).
          default: null
          type: str

           vault  The name of the particular 1Password vault to
                  search, useful if your 1Password user has access to
                  multiple vaults (optional).
          default: null
          type: str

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
      * Tested with `op' version 0.5.5.
      * Based on the [community.general.onepassword] lookup
        plugin by Scott Buchanan <sbuchanan@ri.pn>.

[1mREQUIREMENTS:[0m  `op' 1Password command line utility. See
        https://support.1password.com/command-line/


[1mAUTHOR[0m: Ryan Conway (@Rylon)

[1mEXAMPLES:[0m
# Gather secrets from 1Password, assuming there is a 'password' field:
- name: Get a password
  community.general.onepassword_info:
    search_terms: My 1Password item
  delegate_to: localhost
  register: my_1password_item
  no_log: true       # Don't want to log the secrets to the console!

# Gather secrets from 1Password, with more advanced search terms:
- name: Get a password
  community.general.onepassword_info:
    search_terms:
      - name: My 1Password item
        field: Custom field name       # optional, defaults to 'password'
        section: Custom section name   # optional, defaults to 'None'
        vault: Name of the vault       # optional, only necessary if there is more than 1 Vault available
  delegate_to: localhost
  register: my_1password_item
  no_log: true                         # Don't want to log the secrets to the console!

# Gather secrets combining simple and advanced search terms to retrieve two items, one of which we fetch two
# fields. In the first 'password' is fetched, as a field name is not specified (default behaviour) and in the
# second, 'Custom field name' is fetched, as that is specified explicitly.
- name: Get a password
  community.general.onepassword_info:
    search_terms:
      - My 1Password item              # 'name' is optional when passing a simple string...
      - name: My Other 1Password item  # ...but it can also be set for consistency
      - name: My 1Password item
        field: Custom field name       # optional, defaults to 'password'
        section: Custom section name   # optional, defaults to 'None'
        vault: Name of the vault       # optional, only necessary if there is more than 1 Vault available
      - name: A 1Password item with document attachment
  delegate_to: localhost
  register: my_1password_item
  no_log: true                         # Don't want to log the secrets to the console!

- name: Debug a password (for example)
  ansible.builtin.debug:
    msg: "{{ my_1password_item['onepassword']['My 1Password item'] }}"

[1mRETURN VALUES:[0m

   onepassword  Dictionary of each 1password item matching the given
                search terms, shows what would be returned from the
                third example above.
        returned: success
        sample:
          A 1Password item with document attachment:
            document: the contents of the document attached to this item
          My 1Password item:
            Custom field name: the value of this field
            password: the value of this field
          My Other 1Password item:
            password: the value of this field
        type: dict

