> MODULE [1mcommunity.general.ipinfoio_facts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipinfoio_facts.py)

  Gather IP geolocation facts of a host's IP address using ipinfo.io
  API.

[1mOPTIONS[0m (red indicates it is required):

   http_agent  Set http user agent.
        default: ansible-ipinfoio-module/0.0.1
        type: str

   timeout  HTTP connection timeout in seconds.
        default: 10
        type: int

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
      * Check http://ipinfo.io/ for more information.

[1mAUTHOR[0m: Aleksei Kostiuk (@akostyuk)

[1mEXAMPLES:[0m
# Retrieve geolocation data of a host's IP address
- name: Get IP geolocation data
  community.general.ipinfoio_facts:

[1mRETURN VALUES:[0m

   ansible_facts  Dictionary of IP geolocation facts for a host's IP
                  address.
        returned: changed
        type: complex
        contains:

           city  City name.
          sample: Mountain View
          type: str

           country  ISO 3166-1 alpha-2 country code.
          sample: US
          type: str

           hostname  Domain name.
          sample: google-public-dns-a.google.com
          type: str

           ip  Public IP address of a host.
          sample: 8.8.8.8
          type: str

           loc  Latitude and Longitude of the location.
          sample: 37.3860,-122.0838
          type: str

           org  Organization's name.
          sample: AS3356 Level 3 Communications, Inc.
          type: str

           postal  Postal code.
          sample: '94035'
          type: str

           region  State or province name.
          sample: California
          type: str

