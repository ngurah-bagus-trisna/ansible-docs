> MODULE [1mcommunity.general.datadog_event[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/datadog_event.py)

  Allows to post events to Datadog (www.datadoghq.com) service.
  Uses http://docs.datadoghq.com/api/#events API.

[1mOPTIONS[0m (red indicates it is required):

   aggregation_key  An arbitrary string to use for aggregation.
        default: null
        type: str

   alert_type  Type of alert.
        choices: [error, warning, info, success]
        default: info
        type: str

   api_host  DataDog API endpoint URL.
        default: null
        type: str

   [1mapi_key[0m  Your DataDog API key.
        type: str

   [1mapp_key[0m  Your DataDog app key.
        type: str

   date_happened  POSIX timestamp of the event.
                  Default value is now.
        default: null
        type: int

   host    Host name to associate with the event.
           If not specified, it defaults to the remote system's
           hostname.
        default: null
        type: str

   priority  The priority of the event.
        choices: [normal, low]
        default: normal
        type: str

   tags    Comma separated list of tags to apply to the event.
        default: null
        elements: str
        type: list

   [1mtext[0m    The body of the event.
        type: str

   [1mtitle[0m   The event title.
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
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

[1mAUTHOR[0m: Artūras 'arturaz' Šlajus (@arturaz), Naoya Nakazawa (@n0ts)

[1mEXAMPLES:[0m
- name: Post an event with low priority
  community.general.datadog_event:
    title: Testing from ansible
    text: Test
    priority: low
    api_key: 9775a026f1ca7d1c6c5af9d94d9595a4
    app_key: j4JyCYfefWHhgFgiZUqRm63AXHNZQyPGBfJtAzmN

- name: Post an event with several tags
  community.general.datadog_event:
    title: Testing from ansible
    text: Test
    api_key: 9775a026f1ca7d1c6c5af9d94d9595a4
    app_key: j4JyCYfefWHhgFgiZUqRm63AXHNZQyPGBfJtAzmN
    tags: 'aa,bb,#host:{{ inventory_hostname }}'

- name: Post an event with several tags to another endpoint
  community.general.datadog_event:
    title: Testing from ansible
    text: Test
    api_key: 9775a026f1ca7d1c6c5af9d94d9595a4
    app_key: j4JyCYfefWHhgFgiZUqRm63AXHNZQyPGBfJtAzmN
    api_host: 'https://example.datadoghq.eu'
    tags:
      - aa
      - b
      - '#host:{{ inventory_hostname }}'

