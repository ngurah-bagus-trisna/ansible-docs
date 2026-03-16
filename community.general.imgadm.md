> MODULE [1mcommunity.general.imgadm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/imgadm.py)

  Manage SmartOS virtual machine images through imgadm(1M).

[1mOPTIONS[0m (red indicates it is required):

   force   Force a given operation (where supported by imgadm(1M)).
        default: null
        type: bool

   pool    The zpool to import to or delete images from.
        default: zones
        type: str

   source  URI for the image source.
        default: null
        type: str

   [1mstate[0m   State the object operated on should be in. `imported' is an
           alias for for `present' and `deleted' for `absent'. When
           set to `vacuumed' and `uuid=*', it will remove all unused
           images.
        choices: [present, absent, deleted, imported, updated, vacuumed]
        type: str

   type    Type for image sources.
        choices: [imgapi, docker, dsapi]
        default: imgapi
        type: str

   uuid    Image UUID. Can either be a full UUID or `*' for all
           images.
        default: null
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

[1mAUTHOR[0m: Jasper Lievisse Adriaanse (@jasperla)

[1mEXAMPLES:[0m
- name: Import an image
  community.general.imgadm:
    uuid: '70e3ae72-96b6-11e6-9056-9737fd4d0764'
    state: imported

- name: Delete an image
  community.general.imgadm:
    uuid: '70e3ae72-96b6-11e6-9056-9737fd4d0764'
    state: deleted

- name: Update all images
  community.general.imgadm:
    uuid: '*'
    state: updated

- name: Update a single image
  community.general.imgadm:
    uuid: '70e3ae72-96b6-11e6-9056-9737fd4d0764'
    state: updated

- name: Add a source
  community.general.imgadm:
    source: 'https://datasets.project-fifo.net'
    state: present

- name: Add a Docker source
  community.general.imgadm:
    source: 'https://docker.io'
    type: docker
    state: present

- name: Remove a source
  community.general.imgadm:
    source: 'https://docker.io'
    state: absent

[1mRETURN VALUES:[0m

   source  Source that is managed.
        returned: When not managing an image.
        sample: https://datasets.project-fifo.net
        type: str

   state   State of the target, after execution.
        returned: success
        sample: present
        type: str

   uuid    UUID for an image operated on.
        returned: When not managing an image source.
        sample: 70e3ae72-96b6-11e6-9056-9737fd4d0764
        type: str

