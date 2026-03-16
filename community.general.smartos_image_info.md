> MODULE [1mcommunity.general.smartos_image_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/smartos_image_info.py)

  Retrieve information about all installed images on SmartOS.

[1mOPTIONS[0m (red indicates it is required):

   filters  Criteria for selecting image. Can be any value from image
            manifest and `published_date', `published', `source',
            `clones', and `size'.
            More information can be found at
            https://smartos.org/man/1m/imgadm under `imgadm list'.
        default: null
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

[1mAUTHOR[0m: Adam Števko (@xen0l)

[1mEXAMPLES:[0m
- name: Return information about all installed images
  community.general.smartos_image_info:
  register: result

- name: Return all private active Linux images
  community.general.smartos_image_info:
    filters: "os=linux state=active public=false"
  register: result

- name: Show, how many clones does every image have
  community.general.smartos_image_info:
  register: result

- name: Print information
  ansible.builtin.debug:
    msg: "{{ result.smartos_images[item]['name'] }}-{{ result.smartos_images[item]['version'] }} has {{ result.smartos_images[item]['clones'] }} VM(s)"
  with_items: "{{ result.smartos_images.keys() | list }}"

- name: Print information
  ansible.builtin.debug:
    msg: "{{ smartos_images[item]['name'] }}-{{ smartos_images[item]['version'] }} has {{ smartos_images[item]['clones'] }} VM(s)"
  with_items: "{{ smartos_images.keys() | list }}"

