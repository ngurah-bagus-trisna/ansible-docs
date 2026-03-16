> MODULE [1mcommunity.general.sensu_subscription[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sensu_subscription.py)

  Manage which [4msensu channels[0m a machine should subscribe to.
[1mDEPRECATED: [0m
	Reason: Sensu Core and Sensu Enterprise products have been End of Life since 2019/20.
	Will be removed in: community.general 13.0.0
	Alternatives: Use Sensu Go and its accompanying collection C(sensu.sensu_go).

[1mOPTIONS[0m (red indicates it is required):

   backup  Create a backup file (if yes), including the timestamp
           information so you can get the original file back if you
           somehow clobbered it incorrectly.
        default: false
        type: bool

   [1mname[0m    The name of the channel.
        type: str

   path    Path to the subscriptions JSON file.
        default: /etc/sensu/conf.d/subscriptions.json
        type: str

   state   Whether the machine should subscribe or unsubscribe from
           the channel.
        choices: [present, absent]
        default: present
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

[1mAUTHOR[0m: Anders Ingemann (@andsens)

[1mEXAMPLES:[0m
# Subscribe to the nginx channel
- name: Subscribe to nginx checks
  community.general.sensu_subscription: name=nginx

# Unsubscribe from the common checks channel
- name: Unsubscribe from common checks
  community.general.sensu_subscription: name=common state=absent

[1mRETURN VALUES:[0m

   reasons  The reasons why the module changed or did not change
            something.
        returned: success
        sample: [channel subscription was absent and state is `present']
        type: list

