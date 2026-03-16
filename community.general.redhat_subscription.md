> MODULE [1mcommunity.general.redhat_subscription[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/redhat_subscription.py)

  Manage registration and subscription to the Red Hat Subscription
  Management entitlement platform using the `subscription-manager'
  command, registering using D-Bus if possible.

[1mOPTIONS[0m (red indicates it is required):

   activationkey  Supply an activation key for use with registration.
        default: null
        type: str

   auto_attach  Upon successful registration, auto-consume available
                subscriptions.
                Please note that the alias `autosubscribe' was removed
                in community.general 9.0.0.
        default: null
        type: bool

   consumer_id  References an existing consumer ID to resume using a
                previous registration for this system. If the system's
                identity certificate is lost or corrupted, this option
                allows it to resume using its previous identity and
                subscriptions. The default is to not specify a
                consumer ID so a new ID is created.
        default: null
        type: str

   consumer_name  Name of the system to register, defaults to the
                  hostname.
        default: null
        type: str

   consumer_type  The type of unit to register, defaults to system.
        default: null
        type: str

   environment  Register with a specific environment in the
                destination org. Used with Red Hat Satellite or
                Katello.
        default: null
        type: str

   force_register  Register the system even if it is already
                   registered.
        default: false
        type: bool

   org_id  Organization ID to use in conjunction with activationkey.
        default: null
        type: str

   password  Access.redhat.com or Red Hat Satellite or Katello
             password.
        default: null
        type: str

   pool_ids  Specify subscription pool IDs to consume.
             A pool ID may be specified as a `string' - just the pool
             ID (for example `0123456789abcdef0123456789abcdef'), or
             as a `dict' with the pool ID as the key, and a quantity
             as the value (for example
             `0123456789abcdef0123456789abcdef: 2'. If the quantity is
             provided, it is used to consume multiple entitlements
             from a pool (the pool must support this).
        default: []
        elements: raw
        type: list

   release  Set a release version.
        default: null
        type: str

   rhsm_baseurl  Specify CDN baseurl.
        default: null
        type: str

   rhsm_repo_ca_cert  Specify an alternative location for a CA
                      certificate for CDN.
        default: null
        type: str

   server_hostname  Specify an alternative Red Hat Subscription
                    Management or Red Hat Satellite or Katello server.
        default: null
        type: str

   server_insecure  Enable or disable https server certificate
                    verification when connecting to `server_hostname'.
        default: null
        type: str

   server_port  Specify the port when registering to the Red Hat
                Subscription Management or Red Hat Satellite or
                Katello server.
        default: null
        type: str

   server_prefix  Specify the prefix when registering to the Red Hat
                  Subscription Management or Red Hat Satellite or
                  Katello server.
        default: null
        type: str

   server_proxy_hostname  Specify an HTTP proxy hostname.
        default: null
        type: str

   server_proxy_password  Specify a password for HTTP proxy with basic
                          authentication.
        default: null
        type: str

   server_proxy_port  Specify an HTTP proxy port.
        default: null
        type: str

   server_proxy_scheme  Specify an HTTP proxy scheme, for example
                        `http' or `https'.
        default: null
        type: str

   server_proxy_user  Specify a user for HTTP proxy with basic
                      authentication.
        default: null
        type: str

   state   Whether to register and subscribe (`present'), or
           unregister (`absent') a system.
        choices: [present, absent]
        default: present
        type: str

   syspurpose  Set syspurpose attributes in file
               `/etc/rhsm/syspurpose/syspurpose.json' and synchronize
               these attributes with RHSM server. Syspurpose
               attributes help attach the most appropriate
               subscriptions to the system automatically. When
               `syspurpose.json' file already contains some
               attributes, then new attributes overwrite existing
               attributes. When some attribute is not listed in the
               new list of attributes, the existing attribute will be
               removed from `syspurpose.json' file. Unknown attributes
               are ignored.
        default: null
        type: dict
        suboptions:

           addons  Syspurpose attribute addons.
          default: null
          elements: str
          type: list

           role  Syspurpose attribute role.
          default: null
          type: str

           service_level_agreement  Syspurpose attribute
                                    service_level_agreement.
          default: null
          type: str

           sync  When this option is `true', then syspurpose
                 attributes are synchronized with RHSM server
                 immediately. When this option is `false', then
                 syspurpose attributes will be synchronized with RHSM
                 server by rhsmcertd daemon.
          default: false
          type: bool

           usage  Syspurpose attribute usage.
          default: null
          type: str

   token   Sso.redhat.com API access token.
        default: null
        type: str

   username  Access.redhat.com or Red Hat Satellite or Katello
             username.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * The module tries to use the D-Bus `rhsm' service (part
        of `subscription-manager') to register, starting from
        community.general 6.5.0: this is done so credentials
        (username, password, activation keys) can be passed to
        `rhsm' in a secure way. `subscription-manager' itself
        gets credentials only as arguments of command line
        parameters, which is [4mnot[0m secure, as they can be
        easily stolen by checking the process listing on the
        system. Due to limitations of the D-Bus interface of
        `rhsm', the module will [4mnot[0m use D-Bus for
        registration when trying either to register using
        `token', or when specifying `environment', or when the
        system is old (typically RHEL 7 older than 7.4, RHEL 6,
        and older).
      * In order to register a system, subscription-manager
        requires either a username and password, or an
        activationkey and an Organization ID.
      * Since 2.5 values for `server_hostname',
        `server_insecure', `rhsm_baseurl',
        `server_proxy_hostname', `server_proxy_port',
        `server_proxy_user' and `server_proxy_password' are no
        longer taken from the `/etc/rhsm/rhsm.conf' config file
        and default to `null'.
      * It is possible to interact with `subscription-manager'
        only as root, so root permissions are required to
        successfully run this module.
      * Since community.general 6.5.0, credentials (that is,
        `username' and `password', `activationkey', or `token')
        are needed only in case the the system is not
        registered, or `force_register' is specified; this makes
        it possible to use the module to tweak an already
        registered system, for example attaching pools to it
        (using `pool_ids'), and modifying the `syspurpose'
        attributes (using `syspurpose').

[1mREQUIREMENTS:[0m  subscription-manager, Optionally the `dbus' Python
        library; this is usually included in the OS as
        it is used by `subscription-manager'.


[1mAUTHOR[0m: Barnaby Court (@barnabycourt)

[1mEXAMPLES:[0m
- name: Register as user (joe_user) with password (somepass) and auto-subscribe to available content.
  community.general.redhat_subscription:
    state: present
    username: joe_user
    password: somepass
    auto_attach: true

- name: Same as above but subscribe to a specific pool by ID.
  community.general.redhat_subscription:
    state: present
    username: joe_user
    password: somepass
    pool_ids: 0123456789abcdef0123456789abcdef

- name: Register and subscribe to multiple pools.
  community.general.redhat_subscription:
    state: present
    username: joe_user
    password: somepass
    pool_ids:
      - 0123456789abcdef0123456789abcdef
      - 1123456789abcdef0123456789abcdef

- name: Same as above but consume multiple entitlements.
  community.general.redhat_subscription:
    state: present
    username: joe_user
    password: somepass
    pool_ids:
      - 0123456789abcdef0123456789abcdef: 2
      - 1123456789abcdef0123456789abcdef: 4

- name: Register and pull existing system data.
  community.general.redhat_subscription:
    state: present
    username: joe_user
    password: somepass
    consumer_id: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

- name: Register as user credentials into given environment (against Red Hat Satellite or Katello), and auto-subscribe.
  community.general.redhat_subscription:
    state: present
    username: joe_user
    password: somepass
    environment: Library
    auto_attach: true

- name: Register as user (joe_user) with password (somepass) and a specific release
  community.general.redhat_subscription:
    state: present
    username: joe_user
    password: somepass
    release: 7.4

- name: Register as user (joe_user) with password (somepass), set syspurpose attributes and synchronize them with server
  community.general.redhat_subscription:
    state: present
    username: joe_user
    password: somepass
    auto_attach: true
    syspurpose:
      usage: "Production"
      role: "Red Hat Enterprise Server"
      service_level_agreement: "Premium"
      addons:
        - addon1
        - addon2
      sync: true

[1mRETURN VALUES:[0m

   subscribed_pool_ids  List of pool IDs to which system is now
                        subscribed.
        returned: success
        sample:
          8a85f9815ab905d3015ab928c7005de4: '1'
        type: dict

