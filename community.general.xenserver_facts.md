> MODULE [1mcommunity.general.xenserver_facts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/xenserver_facts.py)

  Reads data out of XenAPI, can be used instead of multiple `xe'
  commands.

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

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts.
        support: full

[1mAUTHOR[0m: Andy Hill (@andyhky), Tim Rupp (@caphrim007), Robin Lee (@cheese)

[1mEXAMPLES:[0m
- name: Gather facts from xenserver
  community.general.xenserver_facts:

- name: Print running VMs
  ansible.builtin.debug:
    msg: "{{ item }}"
  with_items: "{{ xs_vms.keys() }}"
  when: xs_vms[item]['power_state'] == "Running"

# Which will print:
#
# TASK: [Print running VMs] ***********************************************************
# skipping: [10.13.0.22] => (item=CentOS 4.7 (32-bit))
# ok: [10.13.0.22] => (item=Control domain on host: 10.0.13.22) => {
#     "item": "Control domain on host: 10.0.13.22",
#     "msg": "Control domain on host: 10.0.13.22"
# }

