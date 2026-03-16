> MODULE [1mcommunity.general.memset_dns_reload[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/memset_dns_reload.py)

  Request a reload of Memset's DNS infrastructure, and optionally poll
  until it finishes.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  The API key obtained from the Memset control panel.
        type: str

   poll    Boolean value, if set will poll the reload job's status and
           return when the job has completed (unless the 30 second
           timeout is reached first). If the timeout is reached then
           the task will not be marked as failed, but stderr will
           indicate that the polling failed.
        default: false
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

[1mNOTES:[0m
      * DNS reload requests are a best-effort service provided
        by Memset; these generally happen every 15 minutes by
        default, however you can request an immediate reload if
        later tasks rely on the records being created. An API
        key generated using the Memset customer control panel is
        required with the following minimum scope -
        `dns.reload'. If you wish to poll the job status to wait
        until the reload has completed, then `job.status' is
        also required.

[1mAUTHOR[0m: Simon Weald (@glitchcrab)

[1mEXAMPLES:[0m
- name: Submit DNS reload and poll
  community.general.memset_dns_reload:
    api_key: 5eb86c9196ab03919abcf03857163741
    poll: true
  delegate_to: localhost

[1mRETURN VALUES:[0m

   memset_api  Raw response from the Memset API.
        returned: always
        type: complex
        contains:

           error  Whether the job ended in error state.
          returned: always
          sample: true
          type: bool

           finished  Whether the job completed before the result was
                     returned.
          returned: always
          sample: true
          type: bool

           id  Job ID.
          returned: always
          sample: c9cc8ad2a3e3fb8c63ed83c424928ef8
          type: str

           status  Job status.
          returned: always
          sample: DONE
          type: str

           type  Job type.
          returned: always
          sample: dns
          type: str

