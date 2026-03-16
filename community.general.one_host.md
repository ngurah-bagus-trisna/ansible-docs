> MODULE [1mcommunity.general.one_host[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/one_host.py)

  Manages OpenNebula Hosts.

[1mOPTIONS[0m (red indicates it is required):

   api_password  The password or token for XMLRPC authentication.
                 If not specified then the value of the `ONE_PASSWORD'
                 environment variable, if any, is used.
        aliases: [api_token]
        default: null
        type: str

   api_url  The ENDPOINT URL of the XMLRPC server.
            If not specified then the value of the `ONE_URL'
            environment variable, if any, is used.
        aliases: [api_endpoint]
        default: null
        type: str

   api_username  The name of the user for XMLRPC authentication.
                 If not specified then the value of the `ONE_USERNAME'
                 environment variable, if any, is used.
        default: null
        type: str

   cluster_id  The cluster ID.
        default: 0
        type: int

   cluster_name  The cluster specified by name.
        default: null
        type: str

   im_mad_name  The name of the information manager, this values are
                taken from the oned.conf with the tag name IM_MAD
                (name).
        default: kvm
        type: str

   labels  The labels for this host.
        default: null
        elements: str
        type: list

   [1mname[0m    Hostname of the machine to manage.
        type: str

   state   Takes the host to the desired lifecycle state.
           If `absent' the host will be deleted from the cluster.
           If `present' the host will be created in the cluster
           (includes `enabled', `disabled' and `offline' states).
           If `enabled' the host is fully operational.
           `disabled', for example to perform maintenance operations.
           `offline', host is totally offline.
        choices: [absent, present, enabled, disabled, offline]
        default: present
        type: str

   template  The template or attribute changes to merge into the host
             template.
        aliases: [attributes]
        default: null
        type: dict

   validate_certs  Whether to validate the TLS/SSL certificates or
                   not.
                   This parameter is ignored if `PYTHONHTTPSVERIFY'
                   environment variable is used.
        default: true
        type: bool

   vmm_mad_name  The name of the virtual machine manager mad name,
                 this values are taken from the oned.conf with the tag
                 name VM_MAD (name).
        default: kvm
        type: str

   wait_timeout  Time to wait for the desired state to be reached
                 before timeout, in seconds.
        default: 300
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  pyone


[1mAUTHOR[0m: Rafael del Valle (@rvalle)

[1mEXAMPLES:[0m
- name: Create a new host in OpenNebula
  community.general.one_host:
    name: host1
    cluster_id: 1
    api_url: http://127.0.0.1:2633/RPC2

- name: Create a host and adjust its template
  community.general.one_host:
    name: host2
    cluster_name: default
    template:
      LABELS:
        - gold
        - ssd
      RESERVED_CPU: -100

