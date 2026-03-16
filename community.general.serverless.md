> MODULE [1mcommunity.general.serverless[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/serverless.py)

  Provides support for managing Serverless Framework
  (https://serverless.com/) project deployments and stacks.

[1mOPTIONS[0m (red indicates it is required):

   deploy  Whether or not to deploy artifacts after building them.
           When this option is `false' all the functions will be
           built, but no stack update will be run to send them out.
           This is mostly useful for generating artifacts to be
           stored/deployed elsewhere.
        default: true
        type: bool

   force   Whether or not to force full deployment, equivalent to
           serverless `--force' option.
        default: false
        type: bool

   region  AWS region to deploy the service to.
           This parameter defaults to `us-east-1'.
        default: ''
        type: str

   serverless_bin_path  The path of a serverless framework binary
                        relative to the `service_path', for example
                        `node_module/.bin/serverless'.
        default: null
        type: path

   [1mservice_path[0m  The path to the root of the Serverless Service to be
                 operated on.
        type: path

   stage   The name of the serverless framework project stage to
           deploy to.
           This uses the serverless framework default "dev".
        default: ''
        type: str

   state   Goal state of given stage/project.
        choices: [absent, present]
        default: present
        type: str

   verbose  Shows all stack events during deployment, and display any
            Stack Output.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * Currently, the `serverless' command must be in the path
        of the node executing the task. In the future this may
        be a flag.

[1mREQUIREMENTS:[0m  serverless, PyYAML


[1mAUTHOR[0m: Ryan Scott Brown (@ryansb)

[1mEXAMPLES:[0m
- name: Basic deploy of a service
  community.general.serverless:
    service_path: '{{ project_dir }}'
    state: present

- name: Deploy a project, then pull its resource list back into Ansible
  community.general.serverless:
    stage: dev
    region: us-east-1
    service_path: '{{ project_dir }}'
  register: sls

# The cloudformation stack is always named the same as the full service, so the
# cloudformation_info module can get a full list of the stack resources, as
# well as stack events and outputs
- cloudformation_info:
    region: us-east-1
    stack_name: '{{ sls.service_name }}'
    stack_resources: true

- name: Deploy a project using a locally installed serverless binary
  community.general.serverless:
    stage: dev
    region: us-east-1
    service_path: '{{ project_dir }}'
    serverless_bin_path: node_modules/.bin/serverless

[1mRETURN VALUES:[0m

   command  Full `serverless' command run by this module, in case you
            want to re-run the command outside the module.
        returned: always
        sample: serverless deploy --stage production
        type: str

   service_name  The service name specified in the serverless.yml that
                 was just deployed.
        returned: always
        sample: my-fancy-service-dev
        type: str

   state   Whether the stack for the serverless project is
           present/absent.
        returned: always
        type: str

