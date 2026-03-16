> MODULE [1mcommunity.general.librato_annotation[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/librato_annotation.py)

  Create an annotation event on the given annotation stream :name. If
  the annotation stream does not exist, it will be created
  automatically.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  Librato account API key.
        type: str

   description  The description contains extra metadata about a
                particular annotation.
                The description should contain specifics on the
                individual annotation for example `Deployed 9b562b2
                shipped new feature foo!'.
        default: null
        type: str

   end_time  The unix timestamp indicating the time at which the event
             referenced by this annotation ended.
             For events that have a duration, this is a useful way to
             annotate the duration of the event.
        default: null
        type: int

   links   See examples.
        default: null
        elements: dict
        type: list

   name    The annotation stream name.
           If the annotation stream does not exist, it will be created
           automatically.
        default: null
        type: str

   source  A string which describes the originating source of an
           annotation when that annotation is tracked across multiple
           members of a population.
        default: null
        type: str

   start_time  The unix timestamp indicating the time at which the
               event referenced by this annotation started.
        default: null
        type: int

   [1mtitle[0m   The title of an annotation is a string and may contain
           spaces.
           The title should be a short, high-level summary of the
           annotation for example `v45 Deployment'.
        type: str

   [1muser[0m    Librato account username.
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

[1mAUTHOR[0m: Seth Edwards (@Sedward)

[1mEXAMPLES:[0m
- name: Create a simple annotation event with a source
  community.general.librato_annotation:
    user: user@example.com
    api_key: XXXXXXXXXXXXXXXXX
    title: App Config Change
    source: foo.bar
    description: This is a detailed description of the config change

- name: Create an annotation that includes a link
  community.general.librato_annotation:
    user: user@example.com
    api_key: XXXXXXXXXXXXXXXXXX
    name: code.deploy
    title: app code deploy
    description: this is a detailed description of a deployment
    links:
      - rel: example
        href: http://www.example.com/deploy

- name: Create an annotation with a start_time and end_time
  community.general.librato_annotation:
    user: user@example.com
    api_key: XXXXXXXXXXXXXXXXXX
    name: maintenance
    title: Maintenance window
    description: This is a detailed description of maintenance
    start_time: 1395940006
    end_time: 1395954406

