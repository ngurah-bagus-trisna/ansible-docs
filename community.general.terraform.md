> MODULE [1mcommunity.general.terraform[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/terraform.py)

  Provides support for deploying resources with Terraform and pulling
  resource information back into Ansible.

[1mOPTIONS[0m (red indicates it is required):

   backend_config  A group of key-values to provide at init stage to
                   the -backend-config parameter.
        default: null
        type: dict

   backend_config_files  The path to a configuration file to provide
                         at init state to the -backend-config
                         parameter. This can accept a list of paths to
                         multiple configuration files.
        default: null
        elements: path
        type: list

   binary_path  The path of a `terraform' binary to use, relative to
                the 'service_path' unless you supply an absolute path.
        default: null
        type: path

   check_destroy  Apply only when no resources are destroyed. Note
                  that this only prevents "destroy" actions, but not
                  "destroy and re-create" actions. This option is
                  ignored when `state=absent'.
        default: false
        type: bool

   complex_vars  Enable/disable capability to handle complex variable
                 structures for `terraform'.
                 If `true' the `variables' also accepts dictionaries,
                 lists, and booleans to be passed to `terraform'.
                 Strings that are passed are correctly quoted.
                 When disabled, supports only simple variables
                 (strings, integers, and floats), and passes them on
                 unquoted.
        default: false
        type: bool

   force_init  To avoid duplicating infra, if a state file cannot be
               found this will force a `terraform init'. Generally,
               this should be turned off unless you intend to
               provision an entirely new Terraform deployment.
        default: false
        type: bool

   init_reconfigure  Forces backend reconfiguration during init.
        default: false
        type: bool

   lock    Enable statefile locking, if you use a service that accepts
           locks (such as S3+DynamoDB) to store your statefile.
        default: true
        type: bool

   lock_timeout  How long to maintain the lock on the statefile, if
                 you use a service that accepts locks (such as
                 S3+DynamoDB).
        default: null
        type: int

   overwrite_init  Run init even if `.terraform/terraform.tfstate'
                   already exists in `project_path'.
        default: true
        type: bool

   parallelism  Restrict concurrent operations when Terraform applies
                the plan.
        default: null
        type: int

   plan_file  The path to an existing Terraform plan file to apply. If
              this is not specified, Ansible will build a new TF plan
              and execute it. Note that this option is required if
              'state' has the 'planned' value.
        default: null
        type: path

   plugin_paths  List of paths containing Terraform plugin executable
                 files.
                 Plugin executables can be downloaded from
                 https://releases.hashicorp.com/.
                 When set, the plugin discovery and auto-download
                 behavior of Terraform is disabled.
                 The directory structure in the plugin path can be
                 tricky. The Terraform docs
                 https://learn.hashicorp.com/tutorials/terraform/automate-terraform#pre-installed-plugins
                 show a simple directory of files, but actually, the
                 directory structure has to follow the same structure
                 you would see if Terraform auto-downloaded the
                 plugins. See the examples below for a tree output of
                 an example plugin directory.
        default: null
        elements: path
        type: list

   [1mproject_path[0m  The path to the root of the Terraform directory with
                 the `vars.tf'/`main.tf'/etc to use.
        type: path

   provider_upgrade  Allows Terraform init to upgrade providers to
                     versions specified in the project's version
                     constraints.
        default: false
        type: bool

   purge_workspace  Only works with state = absent.
                    If true, the workspace will be deleted after the
                    "terraform destroy" action.
                    The 'default' workspace will not be deleted.
        default: false
        type: bool

   state   Goal state of given stage/project.
        choices: [planned, present, absent]
        default: present
        type: str

   state_file  The path to an existing Terraform state file to use
               when building plan. If this is not specified, the
               default `terraform.tfstate' will be used.
               This option is ignored when plan is specified.
        default: null
        type: path

   targets  A list of specific resources to target in this
            plan/application. The resources selected here will also
            auto-include any dependencies.
        default: []
        elements: str
        type: list

   variables  A group of key-values pairs to override template
              variables or those in variables files. By default, only
              string and number values are allowed, which are passed
              on unquoted.
              Support complex variable structures (lists,
              dictionaries, numbers, and booleans) to reflect
              terraform variable syntax when `complex_vars=true'.
              Ansible integers or floats are mapped to terraform
              numbers.
              Ansible strings are mapped to terraform strings.
              Ansible dictionaries are mapped to terraform objects.
              Ansible lists are mapped to terraform lists.
              Ansible booleans are mapped to terraform booleans.
              [1mNote[0m passwords passed as variables will be
              visible in the log output. Make sure to use
              `no_log=true' in production!.
        default: null
        type: dict

   variables_files  The path to a variables file for Terraform to fill
                    into the TF configurations. This can accept a list
                    of paths to multiple variables files.
        aliases: [variables_file]
        default: null
        elements: path
        type: list

   workspace  The terraform workspace to work with. This sets the
              `TF_WORKSPACE' environmental variable that is used to
              override workspace selection. For more information about
              workspaces have a look at
              https://developer.hashicorp.com/terraform/language/state/workspaces.
        default: default
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full
        version_added: 8.3.0
        version_added_collection: community.general

[1mNOTES:[0m
      * To just run a `terraform plan', use check mode.

[1mREQUIREMENTS:[0m  terraform


[1mAUTHOR[0m: Ryan Scott Brown (@ryansb)

[1mEXAMPLES:[0m
- name: Basic deploy of a service
  community.general.terraform:
    project_path: '{{ project_dir }}'
    state: present

- name: Define the backend configuration at init
  community.general.terraform:
    project_path: 'project/'
    state: "{{ state }}"
    force_init: true
    backend_config:
      region: "eu-west-1"
      bucket: "some-bucket"
      key: "random.tfstate"

- name: Define the backend configuration with one or more files at init
  community.general.terraform:
    project_path: 'project/'
    state: "{{ state }}"
    force_init: true
    backend_config_files:
      - /path/to/backend_config_file_1
      - /path/to/backend_config_file_2

- name: Disable plugin discovery and auto-download by setting plugin_paths
  community.general.terraform:
    project_path: 'project/'
    state: "{{ state }}"
    force_init: true
    plugin_paths:
      - /path/to/plugins_dir_1
      - /path/to/plugins_dir_2

- name: Complex variables example
  community.general.terraform:
    project_path: '{{ project_dir }}'
    state: present
    complex_vars: true
    variables:
      vm_name: "{{ inventory_hostname }}"
      vm_vcpus: 2
      vm_mem: 2048
      vm_additional_disks:
        - label: "Third Disk"
          size: 40
          thin_provisioned: true
          unit_number: 2
        - label: "Fourth Disk"
          size: 22
          thin_provisioned: true
          unit_number: 3
    force_init: true

### Example directory structure for plugin_paths example
# $ tree /path/to/plugins_dir_1
# /path/to/plugins_dir_1/
# └── registry.terraform.io
#     └── hashicorp
#         └── vsphere
#             ├── 1.24.0
#             │   └── linux_amd64
#             │       └── terraform-provider-vsphere_v1.24.0_x4
#             └── 1.26.0
#                 └── linux_amd64
#                     └── terraform-provider-vsphere_v1.26.0_x4

[1mRETURN VALUES:[0m

   command  Full `terraform' command built by this module, in case you
            want to re-run the command outside the module or debug a
            problem.
        returned: always
        sample: terraform apply ...
        type: str

   outputs  A dictionary of all the TF outputs by their assigned name.
            Use `outputs.MyOutputName.value' to access the value.
        returned: on success
        sample: '{"bukkit_arn": {"sensitive": false, "type": "string", "value": "arn:aws:s3:::tf-test-bukkit"}'
        type: complex
        contains:

           sensitive  Whether Terraform has marked this value as
                      sensitive.
          returned: always
          type: bool

           type  The type of the value (string, int, and so on).
          returned: always
          type: str

           value  The value of the output as interpolated by
                  Terraform.
          returned: always
          type: str

   stdout  Full `terraform' command stdout, in case you want to
           display it or examine the event log.
        returned: always
        sample: ''
        type: str

