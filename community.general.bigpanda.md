> MODULE [1mcommunity.general.bigpanda[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bigpanda.py)

  Notify BigPanda when deployments start and end (successfully or
  not). Returns a deployment object containing all the parameters for
  future module calls.

[1mOPTIONS[0m (red indicates it is required):

   [1mcomponent[0m  The name of the component being deployed. Ex: `billing'.
        aliases: [name]
        type: str

   deployment_message  Message about the deployment.
        default: null
        type: str

   description  Free text description of the deployment.
        default: null
        type: str

   env     The environment name, typically `production', `staging',
           and so on.
        default: null
        type: str

   hosts   Name of affected host name. Can be a list.
           If not specified, it defaults to the remote system's
           hostname.
        aliases: [host]
        default: null
        type: str

   owner   The person responsible for the deployment.
        default: null
        type: str

   source_system  Source system used in the requests to the API.
        default: ansible
        type: str

   [1mstate[0m   State of the deployment.
        choices: [started, finished, failed]
        type: str

   [1mtoken[0m   API token.
        type: str

   url     Base URL of the API server.
        default: https://api.bigpanda.io
        type: str

   validate_certs  If `false', SSL certificates for the target URL
                   will not be validated. This should only be used on
                   personally controlled sites using self-signed
                   certificates.
        default: true
        type: bool

   [1mversion[0m  The deployment version.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Hagai Kariti (@hkariti)

[1mEXAMPLES:[0m
- name: Notify BigPanda about a deployment
  community.general.bigpanda:
    component: myapp
    version: '1.3'
    token: '{{ bigpanda_token }}'
    state: started

- name: Notify BigPanda about a deployment
  community.general.bigpanda:
    component: myapp
    version: '1.3'
    token: '{{ bigpanda_token }}'
    state: finished

# If outside servers aren't reachable from your machine, use delegate_to and override hosts:
- name: Notify BigPanda about a deployment
  community.general.bigpanda:
    component: myapp
    version: '1.3'
    token: '{{ bigpanda_token }}'
    hosts: '{{ ansible_hostname }}'
    state: started
  delegate_to: localhost
  register: deployment

- name: Notify BigPanda about a deployment
  community.general.bigpanda:
    component: '{{ deployment.component }}'
    version: '{{ deployment.version }}'
    token: '{{ deployment.token }}'
    state: finished
  delegate_to: localhost

