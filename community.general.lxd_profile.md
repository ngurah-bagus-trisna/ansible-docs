> MODULE [1mcommunity.general.lxd_profile[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/lxd_profile.py)

  Management of LXD profiles.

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

   config  The config for the instance (for example `{"limits.memory":
           "4GB"}').
           See
           https://documentation.ubuntu.com/lxd/en/latest/api/#/profiles/profile_get.
           If the profile already exists and its `config' value in
           metadata obtained from GET /1.0/profiles/<name>
           https://documentation.ubuntu.com/lxd/en/latest/api/#/profiles/profile_get
           are different, then this module tries to apply the
           configurations
           https://documentation.ubuntu.com/lxd/en/latest/api/#/profiles/profile_put.
           Not all config values are supported to apply the existing
           profile. Maybe you need to delete and recreate a profile.
        default: null
        type: dict

   description  Description of the profile.
        default: null
        type: str

   devices  The devices for the profile (for example `{"rootfs":
            {"path": "/dev/kvm", "type": "unix-char"}').
            See
            https://documentation.ubuntu.com/lxd/en/latest/api/#/profiles/profile_get.
        default: null
        type: dict

   merge_profile  Merge the configuration of the present profile with
                  the new desired configuration, instead of replacing
                  it.
        default: false
        type: bool

   [1mname[0m    Name of a profile.
        type: str

   new_name  A new name of a profile.
             If this parameter is specified a profile will be renamed
             to this name.
             See
             https://documentation.ubuntu.com/lxd/en/latest/api/#/profiles/profile_post.
        default: null
        type: str

   project  Project of a profile. See
            https://documentation.ubuntu.com/lxd/en/latest/projects/.
        default: null
        type: str

   snap_url  The unix domain socket path when LXD is installed by snap
             package manager.
        default: unix:/var/snap/lxd/common/lxd/unix.socket
        type: str

   state   Define the state of a profile.
        choices: [present, absent]
        default: present
        type: str

   trust_password  The client trusted password.
                   You need to set this password on the LXD server
                   before running this module using the following
                   command: `lxc config set core.trust_password <some
                   random password>'. See
                   https://www.stgraber.org/2016/04/18/lxd-api-direct-interaction/.
                   If `trust_password' is set, this module send a
                   request for authentication before sending any
                   requests.
        default: null
        type: str

   url     The unix domain socket path or the https URL for the LXD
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
      * Profiles must have a unique name. If you attempt to
        create a profile with a name that already existed in the
        users namespace the module will simply return as
        "unchanged".

[1mAUTHOR[0m: Hiroaki Nakamura (@hnakamur)

[1mEXAMPLES:[0m
# An example for creating a profile
- hosts: localhost
  connection: local
  tasks:
    - name: Create a profile
      community.general.lxd_profile:
        name: macvlan
        state: present
        config: {}
        description: my macvlan profile
        devices:
          eth0:
            nictype: macvlan
            parent: br0
            type: nic

# An example for creating a profile in project mytestproject
- hosts: localhost
  connection: local
  tasks:
    - name: Create a profile
      community.general.lxd_profile:
        name: testprofile
        project: mytestproject
        state: present
        config: {}
        description: test profile in project mytestproject
        devices: {}

# An example for creating a profile via http connection
- hosts: localhost
  connection: local
  tasks:
    - name: Create macvlan profile
      community.general.lxd_profile:
        url: https://127.0.0.1:8443
        # These client_cert and client_key values are equal to the default values.
        # client_cert: "{{ lookup('env', 'HOME') }}/.config/lxc/client.crt"
        # client_key: "{{ lookup('env', 'HOME') }}/.config/lxc/client.key"
        trust_password: mypassword
        name: macvlan
        state: present
        config: {}
        description: my macvlan profile
        devices:
          eth0:
            nictype: macvlan
            parent: br0
            type: nic

# An example for modify/merge a profile
- hosts: localhost
  connection: local
  tasks:
    - name: Merge a profile
      community.general.lxd_profile:
        merge_profile: true
        name: macvlan
        state: present
        config: {}
        description: my macvlan profile
        devices:
          eth0:
            nictype: macvlan
            parent: br0
            type: nic

# An example for deleting a profile
- hosts: localhost
  connection: local
  tasks:
    - name: Delete a profile
      community.general.lxd_profile:
        name: macvlan
        state: absent

# An example for renaming a profile
- hosts: localhost
  connection: local
  tasks:
    - name: Rename a profile
      community.general.lxd_profile:
        name: macvlan
        new_name: macvlan2
        state: present

[1mRETURN VALUES:[0m

   actions  List of actions performed for the profile.
        returned: success
        sample: [create]
        type: list

   logs    The logs of requests and responses.
        returned: when ansible-playbook is invoked with -vvvv.
        sample: (too long to be placed here)
        type: list

   old_state  The old state of the profile.
        returned: success
        sample: absent
        type: str

