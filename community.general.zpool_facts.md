> MODULE [1mcommunity.general.zpool_facts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/zpool_facts.py)

  Gather facts from ZFS pool properties.

[1mOPTIONS[0m (red indicates it is required):

   name    ZFS pool name.
        aliases: [pool, zpool]
        default: null
        type: str

   parsable  Specifies if property values should be displayed in
             machine friendly format.
        default: false
        type: bool

   properties  Specifies which dataset properties should be queried in
               comma-separated format. For more information about
               dataset properties, check zpool(1M) man page.
        default: all
        type: str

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

[1mAUTHOR[0m: Adam Števko (@xen0l)

[1mEXAMPLES:[0m
- name: Gather facts about ZFS pool rpool
  community.general.zpool_facts: pool=rpool

- name: Gather space usage about all imported ZFS pools
  community.general.zpool_facts: properties='free,size'

- name: Print gathered information
  ansible.builtin.debug:
    msg: 'ZFS pool {{ item.name }} has {{ item.free }} free space out of {{ item.size }}.'
  with_items: '{{ ansible_zfs_pools }}'

[1mRETURN VALUES:[0m

   ansible_facts  Dictionary containing all the detailed information
                  about the ZFS pool facts.
        returned: always
        type: complex
        contains:

           ansible_zfs_pools  ZFS pool facts.
          returned: always
          sample:
            allocated: 3.46G
            altroot: '-'
            autoexpand: 'off'
            autoreplace: 'off'
            bootfs: rpool/ROOT/openindiana
            cachefile: '-'
            capacity: 6%
            comment: '-'
            dedupditto: '0'
            dedupratio: 1.00x
            delegation: 'on'
            expandsize: '-'
            failmode: wait
            feature@async_destroy: enabled
            feature@bookmarks: enabled
            feature@edonr: enabled
            feature@embedded_data: active
            feature@empty_bpobj: active
            feature@enabled_txg: active
            feature@extensible_dataset: enabled
            feature@filesystem_limits: enabled
            feature@hole_birth: active
            feature@large_blocks: enabled
            feature@lz4_compress: active
            feature@multi_vdev_crash_dump: enabled
            feature@sha512: enabled
            feature@skein: enabled
            feature@spacemap_histogram: active
            fragmentation: 3%
            free: 46.3G
            freeing: '0'
            guid: '15729052870819522408'
            health: ONLINE
            leaked: '0'
            listsnapshots: 'off'
            name: rpool
            readonly: 'off'
            size: 49.8G
            version: '-'
          type: str

   name    ZFS pool name.
        returned: always
        sample: rpool
        type: str

   parsable  If parsable output should be provided in machine friendly
             format.
        returned: if `parsable=true'
        sample: true
        type: bool

