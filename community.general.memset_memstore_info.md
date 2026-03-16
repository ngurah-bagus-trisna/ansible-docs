> MODULE [1mcommunity.general.memset_memstore_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/memset_memstore_info.py)

  Retrieve Memstore product usage information.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  The API key obtained from the Memset control panel.
        type: str

   [1mname[0m    The Memstore product name (that is, `mstestyaa1').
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
        `memstore.usage'.

[1mAUTHOR[0m: Simon Weald (@glitchcrab)

[1mEXAMPLES:[0m
- name: Get usage for mstestyaa1
  community.general.memset_memstore_info:
    name: mstestyaa1
    api_key: 5eb86c9896ab03919abcf03857163741
  delegate_to: localhost

[1mRETURN VALUES:[0m

   memset_api  Info from the Memset API.
        returned: always
        type: complex
        contains:

           bandwidth  Dictionary of CDN bandwidth facts.
          returned: always
          type: complex
          contains:

             bytes_in  Inbound bandwidth for the last 24 hours in
                       bytes.
            returned: always
            sample: 1000
            type: int

             bytes_out  Outbound bandwidth for the last 24 hours in
                        bytes.
            returned: always
            sample: 1000
            type: int

             requests  Number of requests in the last 24 hours.
            returned: always
            sample: 10
            type: int

           bytes  Space used in bytes.
          returned: always
          sample: 3860997965
          type: int

           cdn_bandwidth  Dictionary of CDN bandwidth facts.
          returned: always
          type: complex
          contains:

             bytes_in  Inbound CDN bandwidth for the last 24 hours in
                       bytes.
            returned: always
            sample: 1000
            type: int

             bytes_out  Outbound CDN bandwidth for the last 24 hours
                        in bytes.
            returned: always
            sample: 1000
            type: int

             requests  Number of requests in the last 24 hours.
            returned: always
            sample: 10
            type: int

           containers  Number of containers.
          returned: always
          sample: 10
          type: int

           objs  Number of objects.
          returned: always
          sample: 1000
          type: int

