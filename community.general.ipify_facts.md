> MODULE [1mcommunity.general.ipify_facts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipify_facts.py)

  If behind NAT and need to know the public IP of your internet
  gateway.

[1mOPTIONS[0m (red indicates it is required):

   api_url  URL of the ipify.org API service.
            `?format=json' will be appended per default.
        default: https://api.ipify.org/
        type: str

   timeout  HTTP connection timeout in seconds.
        default: 10
        type: int

   validate_certs  When set to `false', SSL certificates will not be
                   validated.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts.
        support: full

[1mNOTES:[0m
      * Visit https://www.ipify.org to get more information.

[1mAUTHOR[0m: René Moser (@resmo)

[1mEXAMPLES:[0m
# Gather IP facts from ipify.org
- name: Get my public IP
  community.general.ipify_facts:

# Gather IP facts from your own ipify service endpoint with a custom timeout
- name: Get my public IP
  community.general.ipify_facts:
    api_url: http://api.example.com/ipify
    timeout: 20

[1mRETURN VALUES:[0m

   ipify_public_ip  Public IP of the internet gateway.
        returned: success
        sample: 1.2.3.4
        type: str

