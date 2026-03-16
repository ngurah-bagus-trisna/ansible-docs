> MODULE [1mcommunity.general.nomad_job[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/nomad_job.py)

  Launch a Nomad job.
  Stop a Nomad job.
  Force start a Nomad job.

[1mOPTIONS[0m (red indicates it is required):

   client_cert  Path of certificate for TLS/SSL.
        default: null
        type: path

   client_key  Path of certificate's private key for TLS/SSL.
        default: null
        type: path

   content  Content of Nomad job.
            Either this or `name' must be specified.
        default: null
        type: str

   content_format  Type of content of Nomad job.
        choices: [hcl, json]
        default: hcl
        type: str

   force_start  Force job to started.
        default: false
        type: bool

   [1mhost[0m    FQDN of Nomad server.
        type: str

   name    Name of job for delete, stop and start job without source.
           Name of job for delete, stop and start job without source.
           Either this or `content' must be specified.
        default: null
        type: str

   namespace  Namespace for Nomad.
        default: null
        type: str

   port    Port of Nomad server.
        default: 4646
        type: int

   [1mstate[0m   Deploy or remove job.
        choices: [present, absent]
        type: str

   timeout  Timeout (in seconds) for the request to Nomad.
        default: 5
        type: int

   token   ACL token for authentication.
        default: null
        type: str

   use_ssl  Use TLS/SSL connection.
        default: true
        type: bool

   validate_certs  Enable TLS/SSL certificate validation.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mSEE ALSO:[0m
      * Nomad jobs documentation
           Complete documentation for Nomad API jobs.
           https://www.nomadproject.io/api-docs/jobs/

[1mREQUIREMENTS:[0m  python-nomad


[1mAUTHOR[0m: FERREIRA Christophe (@chris93111)

[1mEXAMPLES:[0m
- name: Create job
  community.general.nomad_job:
    host: localhost
    state: present
    content: "{{ lookup('ansible.builtin.file', 'job.hcl') }}"
    timeout: 120

- name: Connect with port to create job
  community.general.nomad_job:
    host: localhost
    port: 4645
    state: present
    content: "{{ lookup('ansible.builtin.file', 'job.hcl') }}"
    timeout: 120

- name: Stop job
  community.general.nomad_job:
    host: localhost
    state: absent
    name: api

- name: Force job to start
  community.general.nomad_job:
    host: localhost
    state: present
    name: api
    timeout: 120
    force_start: true

