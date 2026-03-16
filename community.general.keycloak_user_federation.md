> MODULE [1mcommunity.general.keycloak_user_federation[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_user_federation.py)

  This module allows you to add, remove or modify Keycloak user
  federations using the Keycloak REST API. It requires access to the
  REST API using OpenID Connect; the user connecting and the client
  being used must have the requisite access rights. In a default
  Keycloak installation, admin-cli and an admin user would work, as
  would a separate client definition with the scope tailored to your
  needs and a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/20.0.2/rest-api/index.html.

[1mOPTIONS[0m (red indicates it is required):

   auth_client_id  OpenID Connect `client_id' to authenticate to the
                   API with.
        default: admin-cli
        type: str

   auth_client_secret  Client Secret to use in conjunction with
                       `auth_client_id' (if required).
        default: null
        type: str

   [1mauth_keycloak_url[0m  URL to the Keycloak instance.
        aliases: [url]
        type: str

   auth_password  Password to authenticate for API access with.
        aliases: [password]
        default: null
        type: str

   auth_realm  Keycloak realm name to authenticate to for API access.
        default: null
        type: str

   auth_username  Username to authenticate for API access with.
        aliases: [username]
        default: null
        type: str

   bind_credential_update_mode  The value of the config parameter
                                `config.bindCredential' is redacted in
                                the Keycloak responses. Comparing the
                                redacted value with the desired value
                                always evaluates to not equal. This
                                means the before and desired states
                                are never equal if the parameter is
                                set.
                                Set to `always' to include
                                `config.bindCredential' in the
                                comparison of before and desired
                                state. Because of the redacted value
                                returned by Keycloak the module will
                                always detect a change and make an
                                update if a `config.bindCredential'
                                value is set.
                                Set to `only_indirect' to exclude
                                `config.bindCredential' when comparing
                                the before state with the desired
                                state. The value of
                                `config.bindCredential' will only be
                                updated if there are other changes to
                                the user federation that require an
                                update.
        choices: [always, only_indirect]
        default: always
        type: str

   config  Dict specifying the configuration options for the provider;
           the contents differ depending on the value of
           `provider_id'. Examples are given below for `ldap',
           `kerberos' and `sssd'. It is easiest to obtain valid config
           values by dumping an already-existing user federation
           configuration through check-mode in the `existing' field.
           The value `sssd' has been supported since community.general
           4.2.0.
        default: null
        type: dict
        suboptions:

           allowKerberosAuthentication  Enable/disable HTTP
                                        authentication of users with
                                        SPNEGO/Kerberos tokens. The
                                        data about authenticated users
                                        will be provisioned from this
                                        LDAP server.
          default: false
          type: bool

           allowPasswordAuthentication  Enable/disable possibility of
                                        username/password
                                        authentication against
                                        Kerberos database.
          default: null
          type: bool

           authType  Type of the Authentication method used during
                     LDAP Bind operation. It is used in most of the
                     requests sent to the LDAP server.
          choices: [none, simple]
          default: none
          type: str

           batchSizeForSync  Count of LDAP users to be imported from
                             LDAP to Keycloak within a single
                             transaction.
          default: 1000
          type: int

           bindCredential  Password of LDAP admin.
          default: null
          type: str

           bindDn  DN of LDAP user which will be used by Keycloak to
                   access LDAP server.
          default: null
          type: str

           cachePolicy  Cache Policy for this storage provider.
          choices: [DEFAULT, EVICT_DAILY, EVICT_WEEKLY, MAX_LIFESPAN, NO_CACHE]
          default: DEFAULT
          type: str

           changedSyncPeriod  Period for synchronization of changed or
                              newly created LDAP users in seconds.
          default: -1
          type: int

           connectionPooling  Determines if Keycloak should use
                              connection pooling for accessing LDAP
                              server.
          default: true
          type: bool

           connectionPoolingAuthentication  A list of space-separated
                                            authentication types of
                                            connections that may be
                                            pooled.
          choices: [none, simple, DIGEST-MD5]
          default: null
          type: str

           connectionPoolingDebug  A string that indicates the level
                                   of debug output to produce. Example
                                   valid values are `fine' (trace
                                   connection creation and removal)
                                   and `all' (all debugging
                                   information).
          default: null
          type: str

           connectionPoolingInitSize  The number of connections per
                                      connection identity to create
                                      when initially creating a
                                      connection for the identity.
          default: null
          type: int

           connectionPoolingMaxSize  The maximum number of connections
                                     per connection identity that can
                                     be maintained concurrently.
          default: null
          type: int

           connectionPoolingPrefSize  The preferred number of
                                      connections per connection
                                      identity that should be
                                      maintained concurrently.
          default: null
          type: int

           connectionPoolingProtocol  A list of space-separated
                                      protocol types of connections
                                      that may be pooled. Valid types
                                      are `plain' and `ssl'.
          default: null
          type: str

           connectionPoolingTimeout  The number of milliseconds that
                                     an idle connection may remain in
                                     the pool without being closed and
                                     removed from the pool.
          default: null
          type: int

           connectionTimeout  LDAP Connection Timeout in milliseconds.
          default: null
          type: int

           connectionUrl  Connection URL to your LDAP server.
          default: null
          type: str

           customUserSearchFilter  Additional LDAP Filter for
                                   filtering searched users. Leave
                                   this empty if you do not need
                                   additional filter.
          default: null
          type: str

           debug  Enable/disable debug logging to standard output for
                  Krb5LoginModule.
          default: null
          type: bool

           editMode  `READ_ONLY' is a read-only LDAP store. `WRITABLE'
                     means data will be synced back to LDAP on demand.
                     `UNSYNCED' means user data will be imported, but
                     not synced back to LDAP.
          choices: [READ_ONLY, WRITABLE, UNSYNCED]
          default: null
          type: str

           enabled  Enable/disable this user federation.
          default: true
          type: bool

           evictionDay  Day of the week the entry will become invalid
                        on.
          default: null
          type: str

           evictionHour  Hour of day the entry will become invalid on.
          default: null
          type: str

           evictionMinute  Minute of day the entry will become invalid
                           on.
          default: null
          type: str

           fullSyncPeriod  Period for full synchronization in seconds.
          default: -1
          type: int

           importEnabled  If `true', LDAP users will be imported into
                          Keycloak DB and synced by the configured
                          sync policies.
          default: true
          type: bool

           kerberosRealm  Name of kerberos realm.
          default: null
          type: str

           keyTab  Location of Kerberos KeyTab file containing the
                   credentials of server principal. For example
                   `/etc/krb5.keytab'.
          default: null
          type: str

           krbPrincipalAttribute  Name of the LDAP attribute, which
                                  refers to Kerberos principal. This
                                  is used to lookup appropriate LDAP
                                  user after successful
                                  Kerberos/SPNEGO authentication in
                                  Keycloak. When this is empty, the
                                  LDAP user will be looked based on
                                  LDAP username corresponding to the
                                  first part of his Kerberos
                                  principal. For instance, for
                                  principal `john@KEYCLOAK.ORG', it
                                  will assume that LDAP username is
                                  `john'.
          default: null
          type: str
          added in: version 8.1.0 of community.general

           maxLifespan  Max lifespan of cache entry in milliseconds.
          default: null
          type: int

           pagination  Does the LDAP server support pagination.
          default: true
          type: bool

           priority  Priority of provider when doing a user lookup.
                     Lowest first.
          default: 0
          type: int

           rdnLDAPAttribute  Name of LDAP attribute, which is used as
                             RDN (top attribute) of typical user DN.
                             Usually it is the same as Username LDAP
                             attribute, however it is not required.
                             For example for Active directory, it is
                             common to use `cn' as RDN attribute when
                             username attribute might be
                             `sAMAccountName'.
          default: null
          type: str

           readTimeout  LDAP Read Timeout in milliseconds. This
                        timeout applies for LDAP read operations.
          default: null
          type: int

           referral  Specifies if LDAP referrals should be followed or
                     ignored. Please note that enabling referrals can
                     slow down authentication as it allows the LDAP
                     server to decide which other LDAP servers to use.
                     This could potentially include untrusted servers.
          choices: [ignore, follow]
          default: null
          type: str
          added in: version 9.5.0 of community.general

           searchScope  For one level, the search applies only for
                        users in the DNs specified by User DNs. For
                        subtree, the search applies to the whole
                        subtree. See LDAP documentation for more
                        details.
          choices: ['1', '2']
          default: '1'
          type: str

           serverPrincipal  Full name of server principal for HTTP
                            service including server and domain name.
                            For example `HTTP/host.foo.org@FOO.ORG'.
                            Use `*' to accept any service principal in
                            the KeyTab file.
          default: null
          type: str

           startTls  Encrypts the connection to LDAP using STARTTLS,
                     which will disable connection pooling.
          default: false
          type: bool

           syncRegistrations  Should newly created users be created
                              within LDAP store? Priority effects
                              which provider is chosen to sync the new
                              user.
          default: false
          type: bool

           trustEmail  If enabled, email provided by this provider is
                       not verified even if verification is enabled
                       for the realm.
          default: false
          type: bool

           updateProfileFirstLogin  Update profile on first login.
          default: null
          type: bool

           useKerberosForPasswordAuthentication  Use Kerberos login
                                                 module for
                                                 authenticate
                                                 username/password
                                                 against Kerberos
                                                 server instead of
                                                 authenticating
                                                 against LDAP server
                                                 with Directory
                                                 Service API.
          default: false
          type: bool

           usePasswordModifyExtendedOp  Use the LDAPv3 Password Modify
                                        Extended Operation (RFC-3062).
                                        The password modify extended
                                        operation usually requires
                                        that LDAP user already has
                                        password in the LDAP server.
                                        So when this is used with
                                        'Sync Registrations', it can
                                        be good to add also 'Hardcoded
                                        LDAP attribute mapper' with
                                        randomly generated initial
                                        password.
          default: false
          type: bool

           useTruststoreSpi  Specifies whether LDAP connection will
                             use the truststore SPI with the
                             truststore configured in
                             standalone.xml/domain.xml. `always' means
                             that it will always use it. `never' means
                             that it will not use it. `ldapsOnly'
                             means that it will use if your connection
                             URL use ldaps.
                             Note even if standalone.xml/domain.xml is
                             not configured, the default Java cacerts
                             or certificate specified by
                             `javax.net.ssl.trustStore' property will
                             be used.
          choices: [always, ldapsOnly, never]
          default: ldapsOnly
          type: str

           userObjectClasses  All values of LDAP objectClass attribute
                              for users in LDAP divided by comma. For
                              example `inetOrgPerson,
                              organizationalPerson'. Newly created
                              Keycloak users will be written to LDAP
                              with all those object classes and
                              existing LDAP user records are found
                              just if they contain all those object
                              classes.
          default: null
          type: str

           usernameLDAPAttribute  Name of LDAP attribute, which is
                                  mapped as Keycloak username. For
                                  many LDAP server vendors it can be
                                  `uid'. For Active directory it can
                                  be `sAMAccountName' or `cn'. The
                                  attribute should be filled for all
                                  LDAP user records you want to import
                                  from LDAP to Keycloak.
          default: null
          type: str

           usersDn  Full DN of LDAP tree where your users are. This DN
                    is the parent of LDAP users.
          default: null
          type: str

           uuidLDAPAttribute  Name of LDAP attribute, which is used as
                              unique object identifier (UUID) for
                              objects in LDAP. For many LDAP server
                              vendors, it is `entryUUID'; however some
                              are different. For example for Active
                              directory it should be `objectGUID'. If
                              your LDAP server does not support the
                              notion of UUID, you can use any other
                              attribute that is supposed to be unique
                              among LDAP users in tree.
          default: null
          type: str

           validatePasswordPolicy  Determines if Keycloak should
                                   validate the password with the
                                   realm password policy before
                                   updating it.
          default: false
          type: bool

           vendor  LDAP vendor (provider).
                   Use short name. For instance, write `rhds' for "Red
                   Hat Directory Server".
          default: null
          type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   id      The unique ID for this user federation. If left empty, the
           user federation will be searched by its `name'.
        default: null
        type: str

   mappers  A list of dicts defining mappers associated with this
            Identity Provider.
        default: null
        elements: dict
        type: list
        suboptions:

           config  Dict specifying the configuration options for the
                   mapper; the contents differ depending on the value
                   of [4midentityProviderMapper[0m.
          default: null
          type: dict

           id  Unique ID of this mapper.
          default: null
          type: str

           name  Name of the mapper. If no ID is given, the mapper
                 will be searched by name.
          default: null
          type: str

           parentId  Unique ID for the parent of this mapper. ID of
                     the user federation will automatically be used if
                     left blank.
          default: null
          type: str

           providerId  The mapper type for this mapper (for instance
                       `user-attribute-ldap-mapper').
          default: null
          type: str

           providerType  Component type for this mapper.
          default: org.keycloak.storage.ldap.mappers.LDAPStorageMapper
          type: str

   name    Display name of provider when linked in admin console.
        default: null
        type: str

   parent_id  Unique ID for the parent of this user federation. Realm
              ID will be automatically used if left blank.
        aliases: [parentId]
        default: null
        type: str

   provider_id  Provider for this user federation. Built-in providers
                are `ldap', `kerberos', and `sssd'. Custom user
                storage providers can also be used.
        aliases: [providerId]
        default: null
        type: str

   provider_type  Component type for user federation (only supported
                  value is
                  `org.keycloak.storage.UserStorageProvider').
        aliases: [providerType]
        default: org.keycloak.storage.UserStorageProvider
        type: str

   realm   The Keycloak realm under which this user federation
           resides.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   remove_unspecified_mappers  Remove mappers that are not specified
                               in the configuration for this
                               federation.
                               Set to `false' to keep mappers that are
                               not listed in `mappers'.
        default: true
        type: bool

   state   State of the user federation.
           On `present', the user federation will be created if it
           does not yet exist, or updated with the parameters you
           provide.
           On `absent', the user federation will be removed if it
           exists.
        choices: [present, absent]
        default: present
        type: str

   token   Authentication token for Keycloak API.
        default: null
        type: str

   validate_certs  Verify TLS certificates (do not disable this in
                   production).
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
        support: full

        [4maction_group:[0m
        description: Use `group/community.general.keycloak' in `module_defaults' to set
          defaults for this module.
        membership:
        - community.general.keycloak
        support: full
        version_added: 10.2.0
        version_added_collection: community.general

[1mAUTHOR[0m: Laurent Paumier (@laurpaum)

[1mEXAMPLES:[0m
- name: Create LDAP user federation
  community.general.keycloak_user_federation:
    auth_keycloak_url: https://keycloak.example.com/auth
    auth_realm: master
    auth_username: admin
    auth_password: password
    realm: my-realm
    name: my-ldap
    state: present
    provider_id: ldap
    provider_type: org.keycloak.storage.UserStorageProvider
    config:
      priority: 0
      enabled: true
      cachePolicy: DEFAULT
      batchSizeForSync: 1000
      editMode: READ_ONLY
      importEnabled: true
      syncRegistrations: false
      vendor: other
      usernameLDAPAttribute: uid
      rdnLDAPAttribute: uid
      uuidLDAPAttribute: entryUUID
      userObjectClasses: inetOrgPerson, organizationalPerson
      connectionUrl: ldaps://ldap.example.com:636
      usersDn: ou=Users,dc=example,dc=com
      authType: simple
      bindDn: cn=directory reader
      bindCredential: password
      searchScope: 1
      validatePasswordPolicy: false
      trustEmail: false
      useTruststoreSpi: ldapsOnly
      connectionPooling: true
      pagination: true
      allowKerberosAuthentication: false
      debug: false
      useKerberosForPasswordAuthentication: false
    mappers:
      - name: "full name"
        providerId: "full-name-ldap-mapper"
        providerType: "org.keycloak.storage.ldap.mappers.LDAPStorageMapper"
        config:
          ldap.full.name.attribute: cn
          read.only: true
          write.only: false

- name: Create Kerberos user federation
  community.general.keycloak_user_federation:
    auth_keycloak_url: https://keycloak.example.com/auth
    auth_realm: master
    auth_username: admin
    auth_password: password
    realm: my-realm
    name: my-kerberos
    state: present
    provider_id: kerberos
    provider_type: org.keycloak.storage.UserStorageProvider
    config:
      priority: 0
      enabled: true
      cachePolicy: DEFAULT
      kerberosRealm: EXAMPLE.COM
      serverPrincipal: HTTP/host.example.com@EXAMPLE.COM
      keyTab: keytab
      allowPasswordAuthentication: false
      updateProfileFirstLogin: false

- name: Create sssd user federation
  community.general.keycloak_user_federation:
    auth_keycloak_url: https://keycloak.example.com/auth
    auth_realm: master
    auth_username: admin
    auth_password: password
    realm: my-realm
    name: my-sssd
    state: present
    provider_id: sssd
    provider_type: org.keycloak.storage.UserStorageProvider
    config:
      priority: 0
      enabled: true
      cachePolicy: DEFAULT

- name: Delete user federation
  community.general.keycloak_user_federation:
    auth_keycloak_url: https://keycloak.example.com/auth
    auth_realm: master
    auth_username: admin
    auth_password: password
    realm: my-realm
    name: my-federation
    state: absent

[1mRETURN VALUES:[0m

   end_state  Representation of user federation after module
              execution.
        returned: on success
        sample:
          config:
            allowPasswordAuthentication: 'false'
            cachePolicy: DEFAULT
            enabled: 'true'
            kerberosRealm: EXAMPLE.COM
            keyTab: /etc/krb5.keytab
            priority: '0'
            serverPrincipal: HTTP/host.example.com@EXAMPLE.COM
            updateProfileFirstLogin: 'false'
          id: cf52ae4f-4471-4435-a0cf-bb620cadc122
          mappers: []
          name: kerberos
          parentId: myrealm
          providerId: kerberos
          providerType: org.keycloak.storage.UserStorageProvider
        type: dict

   existing  Representation of existing user federation.
        returned: always
        sample:
          config:
            allowKerberosAuthentication: 'false'
            authType: simple
            batchSizeForSync: '1000'
            bindCredential: '**********'
            bindDn: cn=directory reader
            cachePolicy: DEFAULT
            changedSyncPeriod: '-1'
            connectionPooling: 'true'
            connectionUrl: ldaps://ldap.example.com:636
            debug: 'false'
            editMode: READ_ONLY
            enabled: 'true'
            fullSyncPeriod: '-1'
            importEnabled: 'true'
            pagination: 'true'
            priority: '0'
            rdnLDAPAttribute: uid
            searchScope: '1'
            syncRegistrations: 'false'
            trustEmail: 'false'
            useKerberosForPasswordAuthentication: 'false'
            useTruststoreSpi: ldapsOnly
            userObjectClasses: inetOrgPerson, organizationalPerson
            usernameLDAPAttribute: uid
            usersDn: ou=Users,dc=example,dc=com
            uuidLDAPAttribute: entryUUID
            validatePasswordPolicy: 'false'
            vendor: other
          id: 01122837-9047-4ae4-8ca0-6e2e891a765f
          mappers:
          - config:
              always.read.value.from.ldap: 'false'
              is.mandatory.in.ldap: 'false'
              ldap.attribute: mail
              read.only: 'true'
              user.model.attribute: email
            id: 17d60ce2-2d44-4c2c-8b1f-1fba601b9a9f
            name: email
            parentId: 01122837-9047-4ae4-8ca0-6e2e891a765f
            providerId: user-attribute-ldap-mapper
            providerType: org.keycloak.storage.ldap.mappers.LDAPStorageMapper
          name: myfed
          parentId: myrealm
          providerId: ldap
          providerType: org.keycloak.storage.UserStorageProvider
        type: dict

   msg     Message as to what action was taken.
        returned: always
        sample: No changes required to user federation 164bb483-c613-482e-80fe-7f1431308799.
        type: str

   proposed  Representation of proposed user federation.
        returned: always
        sample:
          config:
            allowKerberosAuthentication: 'false'
            authType: simple
            batchSizeForSync: '1000'
            bindCredential: '**********'
            bindDn: cn=directory reader
            cachePolicy: DEFAULT
            connectionPooling: 'true'
            connectionUrl: ldaps://ldap.example.com:636
            debug: 'false'
            editMode: READ_ONLY
            enabled: 'true'
            importEnabled: 'true'
            pagination: 'true'
            priority: '0'
            rdnLDAPAttribute: uid
            searchScope: '1'
            syncRegistrations: 'false'
            trustEmail: 'false'
            useKerberosForPasswordAuthentication: 'false'
            useTruststoreSpi: ldapsOnly
            userObjectClasses: inetOrgPerson, organizationalPerson
            usernameLDAPAttribute: uid
            usersDn: ou=Users,dc=example,dc=com
            uuidLDAPAttribute: entryUUID
            validatePasswordPolicy: 'false'
            vendor: other
          name: ldap
          providerId: ldap
          providerType: org.keycloak.storage.UserStorageProvider
        type: dict

