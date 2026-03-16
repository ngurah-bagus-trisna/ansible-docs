> MODULE [1mcommunity.general.sensu_silence[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sensu_silence.py)

  Create and clear (delete) a silence entries using the Sensu API for
  subscriptions and checks.
[1mDEPRECATED: [0m
	Reason: Sensu Core and Sensu Enterprise products have been End of Life since 2019/20.
	Will be removed in: community.general 13.0.0
	Alternatives: Use Sensu Go and its accompanying collection C(sensu.sensu_go).

[1mOPTIONS[0m (red indicates it is required):

   check   Specifies the check which the silence entry applies to.
        default: null
        type: str

   creator  Specifies the entity responsible for this entry.
        default: null
        type: str

   expire  If specified, the silence entry will be automatically
           cleared after this number of seconds.
        default: null
        type: int

   expire_on_resolve  If specified as true, the silence entry will be
                      automatically cleared once the condition it is
                      silencing is resolved.
        default: null
        type: bool

   reason  If specified, this free-form string is used to provide
           context or rationale for the reason this silence entry was
           created.
        default: null
        type: str

   state   Specifies to create or clear (delete) a silence entry using
           the Sensu API.
        choices: [present, absent]
        default: present
        type: str

   [1msubscription[0m  Specifies the subscription which the silence entry
                 applies to.
                 To create a silence entry for a client prepend
                 `client:' to client name. Example -
                 `client:server1.example.dev'.
        type: str

   url     Specifies the URL of the Sensu monitoring host server.
        default: http://127.0.01:4567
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

[1mAUTHOR[0m: Steven Bambling (@smbambling)

[1mEXAMPLES:[0m
# Silence ALL checks for a given client
- name: Silence server1.example.dev
  community.general.sensu_silence:
    subscription: client:server1.example.dev
    creator: "{{ ansible_user_id }}"
    reason: Performing maintenance

# Silence specific check for a client
- name: Silence CPU_Usage check for server1.example.dev
  community.general.sensu_silence:
    subscription: client:server1.example.dev
    check: CPU_Usage
    creator: "{{ ansible_user_id }}"
    reason: Investigation alert issue

# Silence multiple clients from a dict
  silence:
    server1.example.dev:
      reason: 'Deployment in progress'
    server2.example.dev:
      reason: 'Deployment in progress'

- name: Silence several clients from a dict
  community.general.sensu_silence:
    subscription: "client:{{ item.key }}"
    reason: "{{ item.value.reason }}"
    creator: "{{ ansible_user_id }}"
  with_dict: "{{ silence }}"

