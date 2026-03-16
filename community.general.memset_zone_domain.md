> MODULE [1mcommunity.general.memset_zone_domain[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/memset_zone_domain.py)

  Manage DNS zone domains in a Memset account.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  The API key obtained from the Memset control panel.
        type: str

   [1mdomain[0m  The zone domain name. Ensure this value has at most 250
           characters.
        aliases: [name]
        type: str

   state   Indicates desired state of resource.
        choices: [absent, present]
        default: present
        type: str

   [1mzone[0m    The zone to add the domain to (this must already exist).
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

[1mNOTES:[0m
      * Zone domains can be thought of as a collection of
        domains, all of which share the same DNS records (in
        other words, they point to the same IP). An API key
        generated using the Memset customer control panel is
        needed with the following minimum scope -
        `dns.zone_domain_create', `dns.zone_domain_delete',
        `dns.zone_domain_list'.
      * Currently this module can only create one domain at a
        time. Multiple domains should be created using `loop'.

[1mAUTHOR[0m: Simon Weald (@glitchcrab)

[1mEXAMPLES:[0m
# Create the zone domain 'test.com'
- name: Create zone domain
  community.general.memset_zone_domain:
    domain: test.com
    zone: testzone
    state: present
    api_key: 5eb86c9196ab03919abcf03857163741
  delegate_to: localhost

[1mRETURN VALUES:[0m

   memset_api  Domain info from the Memset API.
        returned: when changed or state == present
        type: complex
        contains:

           domain  Domain name.
          returned: always
          sample: example.com
          type: str

           id  Domain ID.
          returned: always
          sample: b0bb1ce851aeea6feeb2dc32fe83bf9c
          type: str

