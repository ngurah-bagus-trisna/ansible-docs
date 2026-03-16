> MODULE [1mcommunity.general.lxd_project[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/lxd_project.py)

  Management of LXD projects.

[1mOPTIONS[0m (red indicates it is required):

   client_cert  The client certificate file path.
                If not specified, it defaults to
                `$HOME/.config/lxc/client.crt'.
        aliases: [cert_file]
        default: null
        type: path

   client_key  The client certificate key file path.
               If not specified, it defaults to
               `$HOME/.config/lxc/client.key'.
        aliases: [key_file]
        default: null
        type: path

   config  The config for the project (for example
           `{"features.profiles": "true"}').
           See
           https://documentation.ubuntu.com/lxd/en/latest/api/#/projects/project_get.
           If the project already exists and its "config" value in
           metadata obtained from `GET /1.0/projects/<name>'
           https://documentation.ubuntu.com/lxd/en/latest/api/#/projects/project_get
           are different, then this module tries to apply the
           configurations
           https://documentation.ubuntu.com/lxd/en/latest/api/#/projects/project_put.
        default: null
        type: dict

   description  Description of the project.
        default: null
        type: str

   merge_project  Merge the configuration of the present project with
                  the new desired configuration, instead of replacing
                  it. If configuration is the same after merged, no
                  change will be made.
        default: false
        type: bool

   [1mname[0m    Name of the project.
        type: str

   new_name  A new name of a project.
             If this parameter is specified a project will be renamed
             to this name.
             See
             https://documentation.ubuntu.com/lxd/en/latest/api/#/projects/project_post.
        default: null
        type: str

   snap_url  The Unix domain socket path when LXD is installed by snap
             package manager.
        default: unix:/var/snap/lxd/common/lxd/unix.socket
        type: str

   state   Define the state of a project.
        choices: [present, absent]
        default: present
        type: str

   trust_password  The client trusted password.
                   You need to set this password on the LXD server
                   before running this module using the following
                   command: `lxc config set core.trust_password <some
                   random password>' See
                   https://www.stgraber.org/2016/04/18/lxd-api-direct-interaction/.
                   If `trust_password' is set, this module send a
                   request for authentication before sending any
                   requests.
        default: null
        type: str

   url     The Unix domain socket path or the https URL for the LXD
           server.
        default: unix:/var/lib/lxd/unix.socket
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

[1mNOTES:[0m
      * Projects must have a unique name. If you attempt to
        create a project with a name that already existed in the
        users namespace the module will simply return as
        "unchanged".

[1mAUTHOR[0m: Raymond Chang (@we10710aa)

[1mEXAMPLES:[0m
# An example for creating a project
- hosts: localhost
  connection: local
  tasks:
    - name: Create a project
      community.general.lxd_project:
        name: ansible-test-project
        state: present
        config: {}
        description: my new project

# An example for renaming a project
- hosts: localhost
  connection: local
  tasks:
    - name: Rename ansible-test-project to ansible-test-project-new-name
      community.general.lxd_project:
        name: ansible-test-project
        new_name: ansible-test-project-new-name
        state: present
        config: {}
        description: my new project

[1mRETURN VALUES:[0m

   actions  List of actions performed for the project.
        elements: str
        returned: success
        sample: [create]
        type: list

   logs    The logs of requests and responses.
        elements: dict
        returned: when ansible-playbook is invoked with -vvvv.
        type: list
        contains:

           request  HTTP request sent to LXD server.
          type: dict
          contains:

             json  JSON body of HTTP request.
            sample: (too long to be placed here)
            type: str

             method  Method of HTTP request.
            sample: GET
            type: str

             timeout  Timeout of HTTP request, `null' if unset.
            sample: null
            type: int

             url  URL path of HTTP request.
            sample: /1.0/projects/test-project
            type: str

           response  HTTP response received from LXD server.
          type: dict
          contains:

             json  JSON of HTTP response.
            sample: (too long to be placed here)
            type: str

           type  Type of actions performed, currently only `sent
                 request'.
          sample: sent request
          type: str

   old_state  The old state of the project.
        returned: success
        sample: absent
        type: str

