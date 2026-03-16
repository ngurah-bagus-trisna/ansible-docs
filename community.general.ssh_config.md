> MODULE [1mcommunity.general.ssh_config[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ssh_config.py)

  Configures SSH hosts with special `IdentityFile's and hostnames.

[1mOPTIONS[0m (red indicates it is required):

   add_keys_to_agent  Sets the `AddKeysToAgent' option.
        default: null
        type: bool

   controlmaster  Sets the `ControlMaster' option.
        choices: ['yes', 'no', ask, auto, autoask]
        default: null
        type: str

   controlpath  Sets the `ControlPath' option.
        default: null
        type: str

   controlpersist  Sets the `ControlPersist' option.
        default: null
        type: str

   dynamicforward  Sets the `DynamicForward' option.
        default: null
        type: str

   forward_agent  Sets the `ForwardAgent' option.
        default: null
        type: bool

   group   Which group this configuration file belongs to.
           If none given, `user' is used.
        default: null
        type: str

   [1mhost[0m    The endpoint this configuration is valid for.
           Can be an actual address on the internet or an alias that
           will connect to the value of `hostname'.
        type: str

   host_key_algorithms  Sets the `HostKeyAlgorithms' option.
        default: null
        type: str

   hostname  The actual host to connect to when connecting to the host
             defined.
        default: null
        type: str

   identities_only  Specifies that SSH should only use the configured
                    authentication identity and certificate files
                    (either the default files, or those explicitly
                    configured in the `ssh_config' files or passed on
                    the ssh command-line), even if `ssh-agent' or a
                    `PKCS11Provider' or `SecurityKeyProvider' offers
                    more identities.
        default: null
        type: bool

   identity_file  The path to an identity file (SSH private key) that
                  will be used when connecting to this host.
                  File need to exist and have mode `0600' to be valid.
        default: null
        type: path

   other_options  Provides the option to specify arbitrary SSH config
                  entry options via a dictionary.
                  The key names must be lower case. Keys with upper
                  case values are rejected.
                  The values must be strings. Other values are
                  rejected.
        default: null
        type: dict

   port    The actual port to connect to when connecting to the host
           defined.
        default: null
        type: str

   proxycommand  Sets the `ProxyCommand' option.
                 Mutually exclusive with `proxyjump'.
        default: null
        type: str

   proxyjump  Sets the `ProxyJump' option.
              Mutually exclusive with `proxycommand'.
        default: null
        type: str

   remote_user  Specifies the user to log in as.
        default: null
        type: str

   ssh_config_file  SSH config file.
                    If `user' and this option are not specified,
                    `/etc/ssh/ssh_config' is used.
                    Mutually exclusive with `user'.
        default: null
        type: path

   state   Whether a host entry should exist or not.
        choices: [present, absent]
        default: present
        type: str

   strict_host_key_checking  Whether to strictly check the host key
                             when doing connections to the remote
                             host.
                             The value `accept-new' is supported since
                             community.general 8.6.0.
        choices: ['yes', 'no', ask, accept-new]
        default: null
        type: str

   user    Which user account this configuration file belongs to.
           If none given and `ssh_config_file' is not specified,
           `/etc/ssh/ssh_config' is used.
           If a user is given, `~/.ssh/config' is used.
           Mutually exclusive with `ssh_config_file'.
        default: null
        type: str

   user_known_hosts_file  Sets the user known hosts file option.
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

[1mREQUIREMENTS:[0m  paramiko


[1mAUTHOR[0m: Björn Andersson (@gaqzi), Abhijeet Kasurde (@Akasurde)

[1mEXAMPLES:[0m
- name: Add a host in the configuration
  community.general.ssh_config:
    user: akasurde
    host: "example.com"
    hostname: "github.com"
    identity_file: "/home/akasurde/.ssh/id_rsa"
    port: '2223'
    state: present
    other_options:
      serveraliveinterval: '30'

- name: Delete a host from the configuration
  community.general.ssh_config:
    ssh_config_file: "{{ ssh_config_test }}"
    host: "example.com"
    state: absent

[1mRETURN VALUES:[0m

   hosts_added  A list of host added.
        returned: success
        sample: [example.com]
        type: list

   hosts_change_diff  A list of host diff changes.
        returned: on change
        sample: [{example.com: {new: {hostname: github.com, identityfile: [/tmp/test_ssh_config/fake_id_rsa],
                port: '2224'}, old: {hostname: github.com, identityfile: [/tmp/test_ssh_config/fake_id_rsa],
                port: '2224'}}}]
        type: list

   hosts_changed  A list of host changed.
        returned: success
        sample: [example.com]
        type: list

   hosts_removed  A list of host removed.
        returned: success
        sample: [example.com]
        type: list

