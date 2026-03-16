> MODULE [1mcommunity.general.pacemaker_cluster[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pacemaker_cluster.py)

  This module can manage a pacemaker cluster and nodes from Ansible
  using the pacemaker CLI.

[1mOPTIONS[0m (red indicates it is required):

   force   Force the change of the cluster state.
        default: true
        type: bool

   node    Specify which node of the cluster you want to manage.
           `null' == the cluster status itself, `all' == check the
           status of all nodes.
        default: null
        type: str

   state   Indicate desired state of the cluster.
        choices: [cleanup, offline, online, restart]
        default: null
        type: str

   timeout  Timeout when the module should considered that the action
            has failed.
        default: 300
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

[1mAUTHOR[0m: Mathieu Bultel (@matbu)

[1mEXAMPLES:[0m
- name: Set cluster Online
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Get cluster state
      community.general.pacemaker_cluster:
        state: online

[1mRETURN VALUES:[0m

   out     The output of the current state of the cluster. It returns
           a list of the nodes state.
        returned: always
        sample: 'out: [["  overcloud-controller-0", " Online"]]}'
        type: str

