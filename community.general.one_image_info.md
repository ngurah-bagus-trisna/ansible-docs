> MODULE [1mcommunity.general.one_image_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/one_image_info.py)

  Gather information on OpenNebula images.

[1mOPTIONS[0m (red indicates it is required):

   api_password  The password or token for XMLRPC authentication.
                 If not specified then the value of the `ONE_PASSWORD'
                 environment variable, if any, is used.
        aliases: [api_token]
        default: null
        type: str

   api_url  The ENDPOINT URL of the XMLRPC server.
            If not specified then the value of the `ONE_URL'
            environment variable, if any, is used.
        aliases: [api_endpoint]
        default: null
        type: str

   api_username  The name of the user for XMLRPC authentication.
                 If not specified then the value of the `ONE_USERNAME'
                 environment variable, if any, is used.
        default: null
        type: str

   ids     A list of images IDs whose facts you want to gather.
           Module can use integers too.
        aliases: [id]
        default: null
        elements: str
        type: list

   name    A `name' of the image whose facts will be gathered.
           If the `name' begins with `~' the `name' will be used as
           regex pattern, which restricts the list of images (whose
           facts will be returned) whose names match specified regex.
           Also, if the `name' begins with `~*' case-insensitive
           matching will be performed.
           See examples for more details.
        default: null
        type: str

   validate_certs  Whether to validate the TLS/SSL certificates or
                   not.
                   This parameter is ignored if `PYTHONHTTPSVERIFY'
                   environment variable is used.
        default: true
        type: bool

   wait_timeout  Time to wait for the desired state to be reached
                 before timeout, in seconds.
        default: 300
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

[1mREQUIREMENTS:[0m  pyone


[1mAUTHOR[0m: Milan Ilic (@ilicmilan), Jan Meerkamp (@meerkampdvv)

[1mEXAMPLES:[0m
- name: Gather facts about all images
  community.general.one_image_info:
  register: result

- name: Print all images facts
  ansible.builtin.debug:
    msg: result

- name: Gather facts about an image using ID
  community.general.one_image_info:
    ids: 123

- name: Gather facts about an image using list of ID
  community.general.one_image_info:
    ids:
      - 123
      - 456
      - 789
      - 0

- name: Gather facts about an image using the name
  community.general.one_image_info:
    name: 'foo-image'
  register: foo_image

- name: Gather facts about all IMAGEs whose name matches regex 'app-image-.*'
  community.general.one_image_info:
    name: '~app-image-.*'
  register: app_images

- name: Gather facts about all IMAGEs whose name matches regex 'foo-image-.*' ignoring cases
  community.general.one_image_info:
    name: '~*foo-image-.*'
  register: foo_images

[1mRETURN VALUES:[0m

   images  A list of images info.
        returned: success
        type: complex
        contains:

           app_clones  The image's list of app_clones ID's.
          elements: int
          sample: [1, 2, 3]
          type: list
          added in: version 9.5.0 of community.general

           clones  The image's list of clones ID's.
          elements: int
          sample: [1, 2, 3]
          type: list
          added in: version 9.5.0 of community.general

           cloning_id  The image's cloning ID.
          sample: -1
          type: int
          added in: version 9.5.0 of community.general

           cloning_ops  The image's cloning operations per second.
          sample: 0
          type: int
          added in: version 9.5.0 of community.general

           datastore  The image's datastore name.
          sample: image_datastore
          type: int
          added in: version 9.5.0 of community.general

           datastore_id  The image's datastore ID.
          sample: 100
          type: int
          added in: version 9.5.0 of community.general

           disk_type  The image's format type.
          sample: 0
          type: int
          added in: version 9.5.0 of community.general

           fstype  The image's filesystem type.
          sample: ext4
          type: str
          added in: version 9.5.0 of community.general

           group_id  The image's group ID.
          sample: 1
          type: int

           group_name  The image's group name.
          sample: one-users
          type: str

           id  The image's ID.
          sample: 153
          type: int

           name  The image's name.
          sample: app1
          type: str

           owner_id  The image's owner ID.
          sample: 143
          type: int

           owner_name  The image's owner name.
          sample: ansible-test
          type: str

           path  The image's filesystem path.
          sample: /var/tmp/hello.qcow2
          type: str
          added in: version 9.5.0 of community.general

           permissions  The image's permissions.
          sample:
            group_a: 0
            group_m: 0
            group_u: 0
            other_a: 0
            other_m: 0
            other_u: 0
            owner_a: 0
            owner_m: 0
            owner_u: 1
          type: dict
          added in: version 9.5.0 of community.general
          contains:

             group_a  The image's group ADMIN permissions.
            sample: 0
            type: str

             group_m  The image's group MANAGE permissions.
            sample: 0
            type: str

             group_u  The image's group USAGE permissions.
            sample: 0
            type: str

             other_a  The image's other users ADMIN permissions.
            sample: 0
            type: str

             other_m  The image's other users MANAGE permissions.
            sample: 0
            type: str

             other_u  The image's other users USAGE permissions.
            sample: 0
            type: str

             owner_a  The image's owner ADMIN permissions.
            sample: 0
            type: str

             owner_m  The image's owner MANAGE permissions.
            sample: 0
            type: str

             owner_u  The image's owner USAGE permissions.
            sample: 1
            type: str

           persistent  The image's persistence status (1 means true, 0
                       means false).
          sample: 1
          type: int
          added in: version 9.5.0 of community.general

           running_vms  The image's count of running vms that use this
                        image.
          sample: 7
          type: int

           size  The image's size in MegaBytes.
          sample: 10000
          type: int
          added in: version 9.5.0 of community.general

           snapshots  The image's list of snapshots.
          sample: [{active: 1, allow_orphans: 1, children: 0, date: 123123, name: SampleName, parent: 1,
              size: 10228}]
          type: list
          added in: version 9.5.0 of community.general

           source  The image's source.
          sample: /var/lib/one//datastores/100/somerandomstringxd
          type: str
          added in: version 9.5.0 of community.general

           state  The image's state.
          sample: READY
          type: str

           target_snapshot  The image's target snapshot.
          sample: 1
          type: int
          added in: version 9.5.0 of community.general

           type  The image's type.
          sample: 0
          type: int
          added in: version 9.5.0 of community.general

           used  The image's usage status.
          sample: true
          type: bool

           vms  The image's list of vm ID's.
          elements: int
          sample: [1, 2, 3]
          type: list
          added in: version 9.5.0 of community.general

