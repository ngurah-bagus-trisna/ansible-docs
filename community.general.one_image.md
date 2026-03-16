> MODULE [1mcommunity.general.one_image[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/one_image.py)

  Manages OpenNebula images.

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

   create  Whether the image should be created if not present.
           This is ignored if `state=absent'.
        default: null
        type: bool

   datastore_id  Use with `create=true' to specify datastore for
                 image.
        default: null
        type: int

   enabled  Whether the image should be enabled or disabled.
        default: null
        type: bool

   id      A `id' of the image you would like to manage.
        default: null
        type: int

   name    A `name' of the image you would like to manage.
           Required if `create=true'.
        default: null
        type: str

   new_name  A name that will be assigned to the existing or new
             image.
             In the case of cloning, by default `new_name' will take
             the name of the origin image with the prefix 'Copy of'.
        default: null
        type: str

   persistent  Whether the image should be persistent or
               non-persistent.
        default: null
        type: bool

   state   `present' - state that is used to manage the image.
           `absent' - delete the image.
           `cloned' - clone the image.
           `renamed' - rename the image to the `new_name'.
        choices: [present, absent, cloned, renamed]
        default: present
        type: str

   template  Use with `create=true' to specify image template.
        default: null
        type: str

   validate_certs  Whether to validate the TLS/SSL certificates or
                   not.
                   This parameter is ignored if `PYTHONHTTPSVERIFY'
                   environment variable is used.
        default: true
        type: bool

   wait_timeout  Seconds to wait until image is ready, deleted or
                 cloned.
        default: 60
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  pyone


[1mAUTHOR[0m: Milan Ilic (@ilicmilan)

[1mEXAMPLES:[0m
- name: Fetch the IMAGE by id
  community.general.one_image:
    id: 45
  register: result

- name: Print the IMAGE properties
  ansible.builtin.debug:
    var: result

- name: Rename existing IMAGE
  community.general.one_image:
    id: 34
    state: renamed
    new_name: bar-image

- name: Disable the IMAGE by id
  community.general.one_image:
    id: 37
    enabled: false

- name: Make the IMAGE persistent
  community.general.one_image:
    id: 37
    persistent: true

- name: Enable the IMAGE by name
  community.general.one_image:
    name: bar-image
    enabled: true

- name: Clone the IMAGE by name
  community.general.one_image:
    name: bar-image
    state: cloned
    new_name: bar-image-clone
  register: result

- name: Delete the IMAGE by id
  community.general.one_image:
    id: '{{ result.id }}'
    state: absent

- name: Make sure IMAGE is present
  community.general.one_image:
    name: myyy-image
    state: present
    create: true
    datastore_id: 100
    template: |
      PATH = "/var/tmp/image"
      TYPE = "OS"
      SIZE = 20512
      FORMAT = "qcow2"
      PERSISTENT = "Yes"
      DEV_PREFIX = "vd"

- name: Make sure IMAGE is present with a longer timeout
  community.general.one_image:
    name: big-image
    state: present
    create: true
    datastore_id: 100
    wait_timeout: 900
    template: |-
      PATH = "https://192.0.2.200/repo/tipa_image.raw"
      TYPE = "OS"
      SIZE = 82048
      FORMAT = "raw"
      PERSISTENT = "Yes"
      DEV_PREFIX = "vd"

[1mRETURN VALUES:[0m

   app_clones  The image's list of app_clones ID's.
        elements: int
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: [1, 2, 3]
        type: list

   clones  The image's list of clones ID's.
        elements: int
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: [1, 2, 3]
        type: list

   cloning_id  The image's cloning ID.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: -1
        type: int

   cloning_ops  The image's cloning operations per second.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 0
        type: int

   datastore  The image's datastore name.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: image_datastore
        type: int

   datastore_id  The image's datastore ID.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 100
        type: int

   disk_type  The image's format type.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 0
        type: str

   fstype  The image's filesystem type.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: ext4
        type: str

   group_id  Image's group ID.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 1
        type: int

   group_name  Image's group name.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: one-users
        type: str

   id      Image ID.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 153
        type: int

   name    Image name.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: app1
        type: str

   owner_id  Image's owner ID.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 143
        type: int

   owner_name  Image's owner name.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: ansible-test
        type: str

   path    The image's filesystem path.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: /var/tmp/hello.qcow2
        type: str

   permissions  The image's permissions.
        returned: when `state=present', `state=cloned', or `state=renamed'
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

   persistent  The image's persistence status (1 means true, 0 means
               false).
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 1
        type: int

   running_vms  Count of running vms that use this image.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 7
        type: int

   size    The image's size in MegaBytes.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 10000
        type: int

   snapshots  The image's list of snapshots.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: [{active: 1, allow_orphans: 1, children: 0, date: 123123, name: SampleName, parent: 1,
            size: 10228}]
        type: list

   source  The image's source.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: /var/lib/one//datastores/100/somerandomstringxd
        type: str

   state   State of image instance.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: READY
        type: str

   target_snapshot  The image's target snapshot.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 1
        type: int

   type    The image's type.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: 0
        type: str

   used    Is image in use.
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: true
        type: bool

   vms     The image's list of vm ID's.
        elements: int
        returned: when `state=present', `state=cloned', or `state=renamed'
        sample: [1, 2, 3]
        type: list

