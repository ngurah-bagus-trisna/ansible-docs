> MODULE [1mcommunity.general.pubnub_blocks[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pubnub_blocks.py)

  This module allows Ansible to interface with the PubNub BLOCKS
  infrastructure by providing the following operations: create /
  remove, start / stop and rename for blocks and create / modify /
  remove for event handlers.

[1mOPTIONS[0m (red indicates it is required):

   account  Name of PubNub account for from which `application' will
            be used to manage blocks.
            User's account will be used if value not set or empty.
        default: ''
        type: str

   [1mapplication[0m  Name of target PubNub application for which blocks
                configuration on specific `keyset' will be done.
        type: str

   cache   In case if single play use blocks management module few
           times it is preferred to enabled 'caching' by making
           previous module to share gathered artifacts and pass them
           to this parameter.
        default: {}
        type: dict

   changes  List of fields which should be changed by block itself
            (does not affect any event handlers).
            Possible options for change is: `name'.
        default: {}
        type: dict

   description  Short block description which will be later visible on
                https://admin.pubnub.com.
                Used only if block does not exists and does not change
                description for existing block.
        default: null
        type: str

   email   Email from account for which new session should be started.
           Not required if `cache' contains result of previous module
           call (in same play).
        default: ''
        type: str

   event_handlers  List of event handlers which should be updated for
                   specified block `name'.
                   Each entry for new event handler should contain:
                   `name', `src', `channels', `event'. `name' used as
                   event handler name which can be used later to make
                   changes to it.
                   `src' is full path to file with event handler code.
                   `channels' is name of channel from which event
                   handler is waiting for events.
                   `event' is type of event which is able to trigger
                   event handler: `js-before-publish',
                   `js-after-publish', `js-after-presence'.
                   Each entry for existing handlers should contain
                   `name' (so target handler can be identified). Rest
                   parameters (`src', `channels' and `event') can be
                   added if changes required for them.
                   It is possible to rename event handler by adding
                   `changes' key to event handler payload and pass
                   dictionary, which will contain single key `name',
                   where new name should be passed.
                   To remove particular event handler it is possible
                   to set `state' for it to `absent' and it will be
                   removed.
        default: []
        elements: dict
        type: list

   [1mkeyset[0m  Name of application's keys set which is bound to managed
           blocks.
        type: str

   [1mname[0m    Name of managed block which will be later visible on
           admin.pubnub.com.
        type: str

   password  Password which match to account to which specified
             `email' belong.
             Not required if `cache' contains result of previous
             module call (in same play).
        default: ''
        type: str

   state   Intended block state after event handlers creation / update
           process will be completed.
        choices: [started, stopped, present, absent]
        default: present
        type: str

   validate_certs  This key allow to try skip certificates check when
                   performing REST API calls. Sometimes host may have
                   issues with certificates on it and this will cause
                   problems to call PubNub REST API.
                   If check should be ignored `false' should be passed
                   to this parameter.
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

[1mREQUIREMENTS:[0m  pubnub_blocks_client >= 1.0


[1mAUTHOR[0m: PubNub <support@pubnub.com> (@pubnub), Sergey Mamontov <sergey@pubnub.com> (@parfeon)

[1mEXAMPLES:[0m
# Event handler create example.
- name: Create single event handler
  community.general.pubnub_blocks:
    email: '{{ email }}'
    password: '{{ password }}'
    application: '{{ app_name }}'
    keyset: '{{ keyset_name }}'
    name: '{{ block_name }}'
    event_handlers:
      - src: '{{ path_to_handler_source }}'
        name: '{{ handler_name }}'
        event: 'js-before-publish'
        channels: '{{ handler_channel }}'

# Change event handler trigger event type.
- name: Change event handler 'event'
  community.general.pubnub_blocks:
    email: '{{ email }}'
    password: '{{ password }}'
    application: '{{ app_name }}'
    keyset: '{{ keyset_name }}'
    name: '{{ block_name }}'
    event_handlers:
      - name: '{{ handler_name }}'
        event: 'js-after-publish'

# Stop block and event handlers.
- name: Stopping block
  community.general.pubnub_blocks:
    email: '{{ email }}'
    password: '{{ password }}'
    application: '{{ app_name }}'
    keyset: '{{ keyset_name }}'
    name: '{{ block_name }}'
    state: stop

# Multiple module calls with cached result passing
- name: Create '{{ block_name }}' block
  register: module_cache
  community.general.pubnub_blocks:
    email: '{{ email }}'
    password: '{{ password }}'
    application: '{{ app_name }}'
    keyset: '{{ keyset_name }}'
    name: '{{ block_name }}'
    state: present
- name: Add '{{ event_handler_1_name }}' handler to '{{ block_name }}'
  register: module_cache
  community.general.pubnub_blocks:
    cache: '{{ module_cache }}'
    application: '{{ app_name }}'
    keyset: '{{ keyset_name }}'
    name: '{{ block_name }}'
    state: present
    event_handlers:
      - src: '{{ path_to_handler_1_source }}'
        name: '{{ event_handler_1_name }}'
        channels: '{{ event_handler_1_channel }}'
        event: 'js-before-publish'
- name: Add '{{ event_handler_2_name }}' handler to '{{ block_name }}'
  register: module_cache
  community.general.pubnub_blocks:
    cache: '{{ module_cache }}'
    application: '{{ app_name }}'
    keyset: '{{ keyset_name }}'
    name: '{{ block_name }}'
    state: present
    event_handlers:
      - src: '{{ path_to_handler_2_source }}'
        name: '{{ event_handler_2_name }}'
        channels: '{{ event_handler_2_channel }}'
        event: 'js-before-publish'
- name: Start '{{ block_name }}' block
  register: module_cache
  community.general.pubnub_blocks:
    cache: '{{ module_cache }}'
    application: '{{ app_name }}'
    keyset: '{{ keyset_name }}'
    name: '{{ block_name }}'
    state: started

[1mRETURN VALUES:[0m

   module_cache  Cached account information. In case if with single
                 play module used few times it is better to pass
                 cached data to next module calls to speed up process.
        returned: always
        type: dict

