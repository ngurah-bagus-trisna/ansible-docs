> MODULE [1mcommunity.general.scaleway_database_backup[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_database_backup.py)

  This module manages database backups on Scaleway account
  https://developer.scaleway.com.

[1mOPTIONS[0m (red indicates it is required):

   api_timeout  HTTP timeout to Scaleway API in seconds.
        aliases: [timeout]
        default: 30
        type: int

   [1mapi_token[0m  Scaleway OAuth token.
        aliases: [oauth_token]
        type: str

   api_url  Scaleway API URL.
        aliases: [base_url]
        default: https://api.scaleway.com
        type: str

   database_name  Name used to identify the database.
                  Required for `present' and `restored' states.
                  Ignored when `state=absent' or `state=exported'.
        default: null
        type: str

   expires_at  Expiration datetime of the database backup (ISO 8601
               format).
               Ignored when `state=absent', `state=exported' or
               `state=restored'.
        default: null
        type: str

   id      UUID used to identify the database backup.
           Required for `absent', `exported' and `restored' states.
        default: null
        type: str

   instance_id  UUID of the instance associated to the database
                backup.
                Required for `present' and `restored' states.
                Ignored when `state=absent' or `state=exported'.
        default: null
        type: str

   name    Name used to identify the database backup.
           Required for `present' state.
           Ignored when `state=absent', `state=exported' or
           `state=restored'.
        default: null
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example `fr-par').
        choices: [fr-par, nl-ams, pl-waw]
        type: str

   state   Indicate desired state of the database backup.
           `present' creates a backup.
           `absent' deletes the backup.
           `exported' creates a download link for the backup.
           `restored' restores the backup to a new database.
        choices: [present, absent, exported, restored]
        default: present
        type: str

   validate_certs  Validate SSL certs of the Scaleway API.
        default: true
        type: bool

   wait    Wait for the instance to reach its desired state before
           returning.
        default: false
        type: bool

   wait_sleep_time  Time to wait before every attempt to check the
                    state of the backup.
        default: 3
        type: int

   wait_timeout  Time to wait for the backup to reach the expected
                 state.
        default: 300
        type: int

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
      * Also see the API documentation on
        https://developer.scaleway.com/.
      * If `api_token' is not set within the module, the
        following environment variables can be used in
        decreasing order of precedence `SCW_TOKEN',
        `SCW_API_KEY', `SCW_OAUTH_TOKEN' or `SCW_API_TOKEN'.
      * If one wants to use a different `api_url' one can also
        set the `SCW_API_URL' environment variable.

[1mAUTHOR[0m: Guillaume Rodriguez (@guillaume_ro_fr)

[1mEXAMPLES:[0m
- name: Create a backup
  community.general.scaleway_database_backup:
    name: 'my_backup'
    state: present
    region: 'fr-par'
    database_name: 'my-database'
    instance_id: '50968a80-2909-4e5c-b1af-a2e19860dddb'

- name: Export a backup
  community.general.scaleway_database_backup:
    id: '6ef1125a-037e-494f-a911-6d9c49a51691'
    state: exported
    region: 'fr-par'

- name: Restore a backup
  community.general.scaleway_database_backup:
    id: '6ef1125a-037e-494f-a911-6d9c49a51691'
    state: restored
    region: 'fr-par'
    database_name: 'my-new-database'
    instance_id: '50968a80-2909-4e5c-b1af-a2e19860dddb'

- name: Remove a backup
  community.general.scaleway_database_backup:
    id: '6ef1125a-037e-494f-a911-6d9c49a51691'
    state: absent
    region: 'fr-par'

[1mRETURN VALUES:[0m

   metadata  Backup metadata.
        returned: when `state=present', `state=exported', or `state=restored'
        sample:
          metadata:
            created_at: '2020-08-06T12:42:05.631049Z'
            database_name: my-database
            download_url: null
            download_url_expires_at: null
            expires_at: null
            id: a15297bd-0c4a-4b4f-8fbb-b36a35b7eb07
            instance_id: 617be32e-6497-4ed7-b4c7-0ee5a81edf49
            instance_name: my-instance
            name: backup_name
            region: fr-par
            size: 600000
            status: ready
            updated_at: '2020-08-06T12:42:10.581649Z'
        type: dict

