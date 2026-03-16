> MODULE [1mcommunity.general.sensu_client[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sensu_client.py)

  Manages Sensu client configuration.
  For more information, refer to the Sensu documentation
  <https://sensuapp.org/docs/latest/reference/clients.html>.
[1mDEPRECATED: [0m
	Reason: Sensu Core and Sensu Enterprise products have been End of Life since 2019/20.
	Will be removed in: community.general 13.0.0
	Alternatives: Use Sensu Go and its accompanying collection C(sensu.sensu_go).

[1mOPTIONS[0m (red indicates it is required):

   address  An address to help identify and reach the client. This is
            only informational, usually an IP address or hostname.
            If not specified it defaults to non-loopback IPv4 address
            as determined by Ruby `Socket.ip_address_list' (provided
            by Sensu).
        default: null
        type: str

   chef    The chef definition scope, used to configure the Sensu
           Enterprise Chef integration (Sensu Enterprise users only).
        default: null
        type: dict

   deregister  If a deregistration event should be created upon Sensu
               client process stop.
               Default is `false'.
        default: null
        type: bool

   deregistration  The deregistration definition scope, used to
                   configure automated Sensu client de-registration.
        default: null
        type: dict

   ec2     The ec2 definition scope, used to configure the Sensu
           Enterprise AWS EC2 integration (Sensu Enterprise users
           only).
        default: null
        type: dict

   keepalive  The keepalive definition scope, used to configure Sensu
              client keepalives behavior (for example keepalive
              thresholds and so).
        default: null
        type: dict

   keepalives  If Sensu should monitor keepalives for this client.
        default: true
        type: bool

   name    A unique name for the client. The name cannot contain
           special characters or spaces.
           If not specified, it defaults to the system hostname as
           determined by Ruby Socket.gethostname (provided by Sensu).
        default: null
        type: str

   puppet  The puppet definition scope, used to configure the Sensu
           Enterprise Puppet integration (Sensu Enterprise users
           only).
        default: null
        type: dict

   redact  Client definition attributes to redact (values) when
           logging and sending client keepalives.
        default: null
        elements: str
        type: list

   registration  The registration definition scope, used to configure
                 Sensu registration event handlers.
        default: null
        type: dict

   safe_mode  If safe mode is enabled for the client. Safe mode
              requires local check definitions in order to accept a
              check request and execute the check.
        default: false
        type: bool

   servicenow  The servicenow definition scope, used to configure the
               Sensu Enterprise ServiceNow integration (Sensu
               Enterprise users only).
        default: null
        type: dict

   socket  The socket definition scope, used to configure the Sensu
           client socket.
        default: null
        type: dict

   state   Whether the client should be present or not.
        choices: [present, absent]
        default: present
        type: str

   subscriptions  An array of client subscriptions, a list of roles
                  and/or responsibilities assigned to the system (for
                  example `webserver').
                  These subscriptions determine which monitoring
                  checks are executed by the client, as check requests
                  are sent to subscriptions.
                  The subscriptions array items must be strings.
        default: null
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: David Moreau Simard (@dmsimard)

[1mEXAMPLES:[0m
# Minimum possible configuration
- name: Configure Sensu client
  community.general.sensu_client:
    subscriptions:
      - default

# With customization
- name: Configure Sensu client
  community.general.sensu_client:
    name: "{{ ansible_fqdn }}"
    address: "{{ ansible_default_ipv4['address'] }}"
    subscriptions:
      - default
      - webserver
    redact:
      - password
    socket:
      bind: 127.0.0.1
      port: 3030
    keepalive:
      thresholds:
        warning: 180
        critical: 300
      handlers:
        - email
      custom:
        - broadcast: irc
      occurrences: 3
  register: client
  notify:
    - Restart sensu-client

- name: Secure Sensu client configuration file
  ansible.builtin.file:
    path: "{{ client['file'] }}"
    owner: "sensu"
    group: "sensu"
    mode: "0600"

- name: Delete the Sensu client configuration
  community.general.sensu_client:
    state: "absent"

[1mRETURN VALUES:[0m

   config  Effective client configuration, when state is present.
        returned: success
        sample:
          name: client
          subscriptions:
          - default
        type: dict

   file    Path to the client configuration file.
        returned: success
        sample: /etc/sensu/conf.d/client.json
        type: str

