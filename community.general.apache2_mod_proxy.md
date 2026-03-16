> MODULE [1mcommunity.general.apache2_mod_proxy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/apache2_mod_proxy.py)

  Set and/or get members' attributes of an Apache httpd 2.4 mod_proxy
  balancer pool, using HTTP POST and GET requests. The httpd mod_proxy
  balancer-member status page has to be enabled and accessible, as
  this module relies on parsing this page.

[1mOPTIONS[0m (red indicates it is required):

   balancer_url_suffix  Suffix of the balancer pool URL required to
                        access the balancer pool status page (for
                        example
                        `balancer_vhost[:port]/balancer_url_suffix').
        default: /balancer-manager/
        type: str

   [1mbalancer_vhost[0m  (IPv4|IPv6|FQDN):port of the Apache httpd 2.4
                   mod_proxy balancer pool.
        type: str

   member_host  (IPv4|IPv6|FQDN) of the balancer member to get or to
                set attributes to. Port number is autodetected and
                should not be specified here.
                If undefined, the community.general.apache2_mod_proxy
                module will return a members list of dictionaries of
                all the current balancer pool members' attributes.
        default: null
        type: str

   state   Desired state of the member host.
           States can be simultaneously invoked by separating them
           with a comma (for example `state=drained,ignore_errors'),
           but it is recommended to specify them as a proper YAML
           list.
           States `present' and `absent' must be used without any
           other state.
        choices: [present, absent, enabled, disabled, drained, hot_standby, ignore_errors]
        default: null
        elements: str
        type: list

   tls     Use https to access balancer management page.
        default: false
        type: bool

   validate_certs  Validate ssl/tls certificates.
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

[1mREQUIREMENTS:[0m  Python package `BeautifulSoup' on Python 2,
        `beautifulsoup4' on Python 3.


[1mAUTHOR[0m: Olivier Boukili (@oboukili)

[1mEXAMPLES:[0m
- name: Get all current balancer pool members attributes
  community.general.apache2_mod_proxy:
    balancer_vhost: 10.0.0.2

- name: Get a specific member attributes
  community.general.apache2_mod_proxy:
    balancer_vhost: myws.mydomain.org
    balancer_suffix: /lb/
    member_host: node1.myws.mydomain.org

# Enable all balancer pool members:
- name: Get attributes
  community.general.apache2_mod_proxy:
    balancer_vhost: '{{ myloadbalancer_host }}'
  register: result

- name: Enable all balancer pool members
  community.general.apache2_mod_proxy:
    balancer_vhost: '{{ myloadbalancer_host }}'
    member_host: '{{ item.host }}'
    state: present
  with_items: '{{ result.members }}'

# Gracefully disable a member from a loadbalancer node:
- name: Step 1
  community.general.apache2_mod_proxy:
    balancer_vhost: '{{ vhost_host }}'
    member_host: '{{ member.host }}'
    state: drained
  delegate_to: myloadbalancernode

- name: Step 2
  ansible.builtin.wait_for:
    host: '{{ member.host }}'
    port: '{{ member.port }}'
    state: drained
  delegate_to: myloadbalancernode

- name: Step 3
  community.general.apache2_mod_proxy:
    balancer_vhost: '{{ vhost_host }}'
    member_host: '{{ member.host }}'
    state: absent
  delegate_to: myloadbalancernode

[1mRETURN VALUES:[0m

   member  Specific balancer member information dictionary, returned
           when the module is invoked with `member_host' parameter.
        returned: success
        sample:
          attributes:
            Busy: '0'
            Elected: '42'
            Factor: '1'
            From: 136K
            Load: '0'
            Route: null
            RouteRedir: null
            Set: '0'
            Status: 'Init Ok '
            To: ' 47K'
            Worker URL: null
          balancer_url: http://10.10.0.2/balancer-manager/
          host: 10.10.0.20
          management_url: http://10.10.0.2/lb/?b=mywsbalancer&w=http://10.10.0.20:8080/ws&nonce=8925436c-79c6-4841-8936-e7d13b79239b
          path: /ws
          port: 8080
          protocol: http
          status:
            disabled: false
            drained: false
            hot_standby: false
            ignore_errors: false
        type: dict

   members  List of member (defined above) dictionaries, returned when
            the module is invoked with no `member_host' and `state'
            args.
        returned: success
        sample: [{attributes: {Busy: '0', Elected: '42', Factor: '1', From: 136K, Load: '0', Route: null,
              RouteRedir: null, Set: '0', Status: 'Init Ok ', To: ' 47K', Worker URL: null},
            balancer_url: 'http://10.10.0.2/balancer-manager/', host: 10.10.0.20, management_url: 'http://10.10.0.2/lb/?b=mywsbalancer&w=http://10.10.0.20:8080/ws&nonce=8925436c-79c6-4841-8936-e7d13b79239b',
            path: /ws, port: 8080, protocol: http, status: {disabled: false, drained: false,
              hot_standby: false, ignore_errors: false}}, {attributes: {Busy: '0', Elected: '42',
              Factor: '1', From: 136K, Load: '0', Route: null, RouteRedir: null, Set: '0',
              Status: 'Init Ok ', To: ' 47K', Worker URL: null}, balancer_url: 'http://10.10.0.2/balancer-manager/',
            host: 10.10.0.21, management_url: 'http://10.10.0.2/lb/?b=mywsbalancer&w=http://10.10.0.21:8080/ws&nonce=8925436c-79c6-4841-8936-e7d13b79239b',
            path: /ws, port: 8080, protocol: http, status: {disabled: false, drained: false,
              hot_standby: false, ignore_errors: false}}]
        type: list

