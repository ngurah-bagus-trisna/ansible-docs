> MODULE [1mcommunity.general.memset_server_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/memset_server_info.py)

  Retrieve server information.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  The API key obtained from the Memset control panel.
        type: str

   [1mname[0m    The server product name (that is, `testyaa1').
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full
        version_added: 3.3.0
        version_added_collection: community.general

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * An API key generated using the Memset customer control
        panel is needed with the following minimum scope -
        `server.info'.

[1mAUTHOR[0m: Simon Weald (@glitchcrab)

[1mEXAMPLES:[0m
- name: Get details for testyaa1
  community.general.memset_server_info:
    name: testyaa1
    api_key: 5eb86c9896ab03919abcf03857163741
  delegate_to: localhost

[1mRETURN VALUES:[0m

   memset_api  Info from the Memset API.
        returned: always
        type: complex
        contains:

           backups  Whether this server has a backup service.
          returned: always
          sample: true
          type: bool

           control_panel  Whether the server has a control panel (for
                          example cPanel).
          returned: always
          sample: cpanel
          type: str

           data_zone  The data zone the server is in.
          returned: always
          sample: Memset Public Cloud
          type: str

           expiry_date  Current expiry date of the server.
          returned: always
          sample: '2018-08-10'
          type: str

           firewall_rule_group  Details about the firewall group this
                                server is in.
          returned: always
          sample:
            default_outbound_policy: RETURN
            name: testyaa-fw1
            nickname: testyaa cPanel rules
            notes: ''
            public: false
            rules:
              51d7db54d39c3544ef7c48baa0b9944f:
                action: ACCEPT
                comment: ''
                dest_ip6s: any
                dest_ips: any
                dest_ports: any
                direction: Inbound
                ip_version: any
                ordering: 2
                protocols: icmp
                rule_group_name: testyaa-fw1
                rule_id: 51d7db54d39c3544ef7c48baa0b9944f
                source_ip6s: any
                source_ips: any
                source_ports: any
          type: dict

           firewall_type  The type of firewall the server has (for
                          example self-managed, managed).
          returned: always
          sample: managed
          type: str

           host_name  The server's hostname.
          returned: always
          sample: testyaa1.miniserver.com
          type: str

           ignore_monitoring_off  When true, Memset does not remind
                                  the customer that monitoring is
                                  disabled.
          returned: always
          sample: true
          type: bool

           ips  List of dictionaries of all IP addresses assigned to
                the server.
          returned: always
          sample: [{address: 1.2.3.4, bytes_in_today: 1000.0, bytes_in_yesterday: 2000.0, bytes_out_today: 1000.0,
              bytes_out_yesterday: 2000.0}]
          type: list

           monitor  Whether the server has monitoring enabled.
          returned: always
          sample: true
          type: bool

           monitoring_level  The server's monitoring level (for
                             example `basic').
          returned: always
          sample: basic
          type: str

           name  Server name (same as the service name).
          returned: always
          sample: testyaa1
          type: str

           network_zones  The network zone(s) the server is in.
          returned: always
          sample: [reading]
          type: list

           nickname  Customer-set nickname for the server.
          returned: always
          sample: database server
          type: str

           no_auto_reboot  Whether or not to reboot the server if
                           monitoring detects it down.
          returned: always
          sample: true
          type: bool

           no_nrpe  Whether Memset should use NRPE to monitor this
                    server.
          returned: always
          sample: true
          type: bool

           os  The server's Operating System.
          returned: always
          sample: debian_stretch_64
          type: str

           penetration_patrol  Intrusion detection support level for
                               this server.
          returned: always
          sample: managed
          type: str

           penetration_patrol_alert_level  The alert level at which
                                           notifications are sent.
          returned: always
          sample: 10
          type: int

           primary_ip  Server's primary IP.
          returned: always
          sample: 1.2.3.4
          type: str

           renewal_price_amount  Renewal cost for the server.
          returned: always
          sample: '30.00'
          type: str

           renewal_price_currency  Currency for renewal payments.
          returned: always
          sample: GBP
          type: str

           renewal_price_vat  VAT rate for renewal payments.
          returned: always
          sample: '20'
          type: str

           start_date  Server's start date.
          returned: always
          sample: '2013-04-10'
          type: str

           status  Current status of the server (for example live,
                   onhold).
          returned: always
          sample: LIVE
          type: str

           support_level  Support level included with the server.
          returned: always
          sample: managed
          type: str

           type  What this server is (for example `dedicated').
          returned: always
          sample: miniserver
          type: str

           vlans  Dictionary of tagged and untagged VLANs this server
                  is in.
          returned: always
          sample:
            tagged: []
            untagged:
            - testyaa-vlan1
            - testyaa-vlan2
          type: dict

           vulnscan  Vulnerability scanning level.
          returned: always
          sample: basic
          type: str

