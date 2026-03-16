> MODULE [1mcommunity.general.jenkins_node[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/jenkins_node.py)

  Manage Jenkins nodes with Jenkins REST API.

[1mOPTIONS[0m (red indicates it is required):

   labels  When specified, sets the Jenkins node labels.
        default: null
        elements: str
        type: list

   [1mname[0m    Name of the Jenkins node to manage.
        type: str

   num_executors  When specified, sets the Jenkins node executor
                  count.
        default: null
        type: int

   offline_message  Specifies the offline reason message to be set
                    when configuring the Jenkins node state.
                    If `offline_message' is given and requested
                    `state' is not `disabled', an error will be
                    raised.
                    Internally `offline_message' is set using the
                    `toggleOffline' API, so updating the message when
                    the node is already offline (current state
                    `disabled') is not possible. In this case, a
                    warning will be issued.
        default: null
        type: str

   state   Specifies whether the Jenkins node should be `present'
           (created), `absent' (deleted), `enabled' (online) or
           `disabled' (offline).
        choices: [enabled, disabled, present, absent]
        default: present
        type: str

   token   API token to authenticate with the Jenkins server.
        default: null
        type: str

   url     URL of the Jenkins server.
        default: http://localhost:8080
        type: str

   user    User to authenticate with the Jenkins server.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - Check mode is unable to show configuration changes for a node that is not yet present.
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  python-jenkins >= 0.4.12


[1mAUTHOR[0m: Connor Newton (@phyrwork)

[1mEXAMPLES:[0m
- name: Create a Jenkins node using token authentication
  community.general.jenkins_node:
    url: http://localhost:8080
    user: jenkins
    token: 11eb751baabb66c4d1cb8dc4e0fb142cde
    name: my-node
    state: present

- name: Set number of executors on Jenkins node
  community.general.jenkins_node:
    name: my-node
    state: present
    num_executors: 4

- name: Set labels on Jenkins node
  community.general.jenkins_node:
    name: my-node
    state: present
    labels:
      - label-1
      - label-2
      - label-3

- name: Set Jenkins node offline with offline message.
  community.general.jenkins_node:
    name: my-node
    state: disabled
    offline_message: >-
      This node is offline for some reason.

[1mRETURN VALUES:[0m

   configured  Whether or not the Jenkins node was configured by the
               task.
        returned: success
        type: bool

   created  Whether or not the Jenkins node was created by the task.
        returned: success
        type: bool

   deleted  Whether or not the Jenkins node was deleted by the task.
        returned: success
        type: bool

   disabled  Whether or not the Jenkins node was disabled by the task.
        returned: success
        type: bool

   enabled  Whether or not the Jenkins node was enabled by the task.
        returned: success
        type: bool

   name    Name of the Jenkins node.
        returned: success
        sample: my-node
        type: str

   state   State of the Jenkins node.
        returned: success
        sample: present
        type: str

   url     URL used to connect to the Jenkins server.
        returned: success
        sample: https://jenkins.mydomain.com
        type: str

   user    User used for authentication.
        returned: success
        sample: jenkins
        type: str

