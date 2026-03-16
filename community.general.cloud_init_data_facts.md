> MODULE [1mcommunity.general.cloud_init_data_facts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/cloud_init_data_facts.py)

  Gathers facts by reading the `status.json' and `result.json' of
  cloud-init.

[1mOPTIONS[0m (red indicates it is required):

   filter  Filter facts.
        choices: [status, result]
        default: null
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

[1mNOTES:[0m
      * See http://cloudinit.readthedocs.io/ for more
        information about cloud-init.

[1mAUTHOR[0m: René Moser (@resmo)

[1mEXAMPLES:[0m
- name: Gather all facts of cloud init
  community.general.cloud_init_data_facts:
  register: result

- ansible.builtin.debug:
    var: result

- name: Wait for cloud init to finish
  community.general.cloud_init_data_facts:
    filter: status
  register: res
  until: "res.cloud_init_data_facts.status.v1.stage is defined and not res.cloud_init_data_facts.status.v1.stage"
  retries: 50
  delay: 5

[1mRETURN VALUES:[0m

   cloud_init_data_facts  Facts of result and status.
        returned: success
        sample: '{ "status": { "v1": { "datasource": "DataSourceCloudStack", "errors": []
          }, "result": { "v1": { "datasource": "DataSourceCloudStack", "init": { "errors":
          [], "finished": 1522066377.0185432, "start": 1522066375.2648022 }, "init-local":
          { "errors": [], "finished": 1522066373.70919, "start": 1522066373.4726632 }, "modules-config":
          { "errors": [], "finished": 1522066380.9097016, "start": 1522066379.0011985 }, "modules-final":
          { "errors": [], "finished": 1522066383.56594, "start": 1522066382.3449218 }, "stage":
          null } }'
        type: dict

