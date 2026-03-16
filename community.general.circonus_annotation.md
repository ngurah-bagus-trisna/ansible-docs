> MODULE [1mcommunity.general.circonus_annotation[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/circonus_annotation.py)

  Create an annotation event with a given category, title and
  description. Optionally start, end or durations can be provided.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  Circonus API key.
        type: str

   [1mcategory[0m  Annotation Category.
        type: str

   [1mdescription[0m  Description of annotation.
        type: str

   duration  Duration in seconds of annotation.
        default: 0
        type: int

   start   Unix timestamp of event start.
           If not specified, it defaults to "now".
        default: null
        type: int

   stop    Unix timestamp of event end.
           If not specified, it defaults to "now" + `duration'.
        default: null
        type: int

   [1mtitle[0m   Title of annotation.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  requests (either >= 2.0.0 for Python 3, or >= 1.0.0
        for Python 2)


[1mAUTHOR[0m: Nick Harring (@NickatEpic)

[1mEXAMPLES:[0m
- name: Create a simple annotation event with a source, defaults to start and end time of now
  community.general.circonus_annotation:
    api_key: XXXXXXXXXXXXXXXXX
    title: App Config Change
    description: This is a detailed description of the config change
    category: This category groups like annotations

- name: Create an annotation with a duration of 5 minutes and a default start time of now
  community.general.circonus_annotation:
    api_key: XXXXXXXXXXXXXXXXX
    title: App Config Change
    description: This is a detailed description of the config change
    category: This category groups like annotations
    duration: 300

- name: Create an annotation with a start_time and end_time
  community.general.circonus_annotation:
    api_key: XXXXXXXXXXXXXXXXX
    title: App Config Change
    description: This is a detailed description of the config change
    category: This category groups like annotations
    start_time: 1395940006
    end_time: 1395954407

[1mRETURN VALUES:[0m

   annotation  Details about the created annotation.
        returned: success
        type: complex
        contains:

           _cid  Annotation identifier.
          returned: success
          sample: /annotation/100000
          type: str

           _created  Creation timestamp.
          returned: success
          sample: 1502236928
          type: int

           _last_modified  Last modification timestamp.
          returned: success
          sample: 1502236928
          type: int

           _last_modified_by  Last modified by.
          returned: success
          sample: /user/1000
          type: str

           category  Category of the created annotation.
          returned: success
          sample: alerts
          type: str

           description  Description of the created annotation.
          returned: success
          sample: Host is down.
          type: str

           rel_metrics  Array of metrics related to this annotation,
                        each metrics is a string.
          returned: success
          sample: [54321_kbps]
          type: list

           start  Timestamp, since annotation applies.
          returned: success
          sample: Host is down.
          type: int

           stop  Timestamp, since annotation ends.
          returned: success
          sample: Host is down.
          type: str

           title  Title of the created annotation.
          returned: success
          sample: WARNING
          type: str

