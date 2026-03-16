> MODULE [1mcommunity.general.proxmox_template[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_template.py)

  Allows you to upload/delete templates in Proxmox VE cluster.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_host[0m  Specify the target host of the Proxmox VE cluster.
        type: str

   api_password  Specify the password to authenticate with.
                 You can use `PROXMOX_PASSWORD' environment variable.
        default: null
        type: str

   api_port  Specify the target port of the Proxmox VE cluster.
             Uses the `PROXMOX_PORT' environment variable if not
             specified.
        default: null
        type: int

   api_token_id  Specify the token ID.
                 Requires `proxmoxer>=1.1.0' to work.
        default: null
        type: str

   api_token_secret  Specify the token secret.
                     Requires `proxmoxer>=1.1.0' to work.
        default: null
        type: str

   [1mapi_user[0m  Specify the user to authenticate with.
        type: str

   checksum  The checksum to validate against.
             Checksums are often provided by software distributors to
             verify that a download is not corrupted.
             Checksums can usually be found on the distributors
             download page in the form of a file or string.
             If specified, `checksum_algorithm' must also be
             specified.
        default: null
        type: str

   checksum_algorithm  Algorithm used to verify the checksum.
                       If specified, `checksum' must also be
                       specified.
        choices: [md5, sha1, sha224, sha256, sha384, sha512]
        default: null
        type: str

   content_type  Content type.
                 Required only for `state=present'.
        choices: [vztmpl, iso]
        default: vztmpl
        type: str

   force   It can only be used with `state=present', existing template
           will be overwritten.
        default: false
        type: bool

   node    Proxmox VE node on which to operate.
        default: null
        type: str

   src     Path to uploaded file.
           Exactly one of `src' or `url' is required for
           `state=present'.
        default: null
        type: path

   state   Indicate desired state of the template.
        choices: [present, absent]
        default: present
        type: str

   storage  Target storage.
        default: local
        type: str

   template  The template name.
             Required for `state=absent' to delete a template.
             Required for `state=present' to download an appliance
             container template (pveam).
        default: null
        type: str

   timeout  Timeout for operations.
        default: 30
        type: int

   url     URL to file to download.
           Exactly one of `src' or `url' is required for
           `state=present'.
        default: null
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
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

        [4maction_group:[0m
        description: Use `group/community.general.proxmox' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.proxmox
        support: full
        version_added: 9.0.0
        version_added_collection: community.general

[1mNOTES:[0m
      * Requires `proxmoxer' and `requests' modules on host.
        Those modules can be installed with ansible.builtin.pip.
      * `proxmoxer' >= 1.2.0 requires `requests_toolbelt' to
        upload files larger than 256 MB.

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Sergei Antipov (@UnderGreen)

[1mEXAMPLES:[0m
---
- name: Upload new openvz template with minimal options
  community.general.proxmox_template:
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    src: ~/ubuntu-14.04-x86_64.tar.gz

- name: Pull new openvz template with minimal options
  community.general.proxmox_template:
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    url: https://ubuntu-mirror/ubuntu-14.04-x86_64.tar.gz

- name: >
    Upload new openvz template with minimal options use environment
    PROXMOX_PASSWORD variable(you should export it before)
  community.general.proxmox_template:
    node: uk-mc02
    api_user: root@pam
    api_host: node1
    src: ~/ubuntu-14.04-x86_64.tar.gz

- name: Upload new openvz template with all options and force overwrite
  community.general.proxmox_template:
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    storage: local
    content_type: vztmpl
    src: ~/ubuntu-14.04-x86_64.tar.gz
    force: true

- name: Pull new openvz template with all options and force overwrite
  community.general.proxmox_template:
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    storage: local
    content_type: vztmpl
    url: https://ubuntu-mirror/ubuntu-14.04-x86_64.tar.gz
    force: true

- name: Delete template with minimal options
  community.general.proxmox_template:
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    template: ubuntu-14.04-x86_64.tar.gz
    state: absent

- name: Download proxmox appliance container template
  community.general.proxmox_template:
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    storage: local
    content_type: vztmpl
    template: ubuntu-20.04-standard_20.04-1_amd64.tar.gz

- name: Download and verify a template's checksum
  community.general.proxmox_template:
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    url: ubuntu-20.04-standard_20.04-1_amd64.tar.gz
    checksum_algorithm: sha256
    checksum: 65d860160bdc9b98abf72407e14ca40b609417de7939897d3b58d55787aaef69

