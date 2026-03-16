> MODULE [1mcommunity.general.manageiq_provider[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/manageiq_provider.py)

  The manageiq_provider module supports adding, updating, and deleting
  provider in ManageIQ.

[1mOPTIONS[0m (red indicates it is required):

   alerts  Alerts endpoint connection information.
        default: null
        type: dict
        suboptions:

           auth_key  Provider's API endpoint authentication bearer
                     token. defaults to None.
          default: null
          type: str

           certificate_authority  The CA bundle string with custom
                                  certificates. defaults to None.
          default: null
          type: str

           [1mhostname[0m  The provider's API hostname.
          type: str

           password  Provider's API endpoint authentication password.
                     defaults to None.
          default: null
          type: str

           path  TODO needs documentation.
          default: null
          type: str

           port  The provider's API port.
          default: null
          type: int

           project  TODO needs documentation.
          default: null
          type: str

           role  TODO needs documentation.
          default: null
          type: str

           security_protocol  How SSL certificates should be used for
                              HTTPS requests. defaults to None.
          choices: [ssl-with-validation, ssl-with-validation-custom-ca, ssl-without-validation, non-ssl]
          default: null
          type: str

           subscription  TODO needs documentation.
          default: null
          type: str

           uid_ems  TODO needs documentation.
          default: null
          type: str

           userid  Provider's API endpoint authentication userid.
                   defaults to None.
          default: null
          type: str

           validate_certs  Whether SSL certificates should be verified
                           for HTTPS requests (deprecated). defaults
                           to True.
          aliases: [verify_ssl]
          default: true
          type: bool

   api_version  The OpenStack Keystone API version.
        choices: [v2, v3]
        default: null
        type: str

   azure_tenant_id  Tenant ID. defaults to None.
        aliases: [keystone_v3_domain_id]
        default: null
        type: str

   host_default_vnc_port_end  The last port in the host VNC range.
        default: null
        type: str

   host_default_vnc_port_start  The first port in the host VNC range.
        default: null
        type: str

   manageiq_connection  ManageIQ connection configuration information.
        default: null
        type: dict
        suboptions:

           ca_cert  The path to a CA bundle file or directory with
                    certificates.
          aliases: [ca_bundle_path]
          default: null
          type: str

           password  ManageIQ password. `MIQ_PASSWORD' environment
                     variable if set. Otherwise, required if no token
                     is passed in.
          default: null
          type: str

           token  ManageIQ token. `MIQ_TOKEN' environment variable if
                  set. Otherwise, required if no username or password
                  is passed in.
          default: null
          type: str

           url  ManageIQ environment URL. `MIQ_URL' environment
                variable if set. Otherwise, it is required to pass it.
          default: null
          type: str

           username  ManageIQ username. `MIQ_USERNAME' environment
                     variable if set. Otherwise, required if no token
                     is passed in.
          default: null
          type: str

           validate_certs  Whether SSL certificates should be verified
                           for HTTPS requests.
          aliases: [verify_ssl]
          default: true
          type: bool

   metrics  Metrics endpoint connection information.
        default: null
        type: dict
        suboptions:

           auth_key  Provider's API endpoint authentication bearer
                     token.
          default: null
          type: str

           certificate_authority  The CA bundle string with custom
                                  certificates.
          default: null
          type: str

           [1mhostname[0m  The provider's API hostname.
          type: str

           password  Provider's API endpoint authentication password.
          default: null
          type: str

           path  Database name for oVirt metrics. Defaults to
                 `ovirt_engine_history'.
          default: null
          type: str

           port  The provider's API port.
          default: null
          type: int

           project  TODO needs documentation.
          default: null
          type: str

           role  TODO needs documentation.
          default: null
          type: str

           security_protocol  How SSL certificates should be used for
                              HTTPS requests.
          choices: [ssl-with-validation, ssl-with-validation-custom-ca, ssl-without-validation, non-ssl]
          default: null
          type: str

           subscription  TODO needs documentation.
          default: null
          type: str

           uid_ems  TODO needs documentation.
          default: null
          type: str

           userid  Provider's API endpoint authentication userid.
          default: null
          type: str

           validate_certs  Whether SSL certificates should be verified
                           for HTTPS requests (deprecated).
          aliases: [verify_ssl]
          default: true
          type: bool

   [1mname[0m    The provider's name.
        type: str

   project  Google Compute Engine Project ID.
        default: null
        type: str

   provider  Default endpoint connection information, required if
             state is true.
        default: null
        type: dict
        suboptions:

           auth_key  Provider's API endpoint authentication bearer
                     token.
          default: null
          type: str

           certificate_authority  The CA bundle string with custom
                                  certificates.
          default: null
          type: str

           [1mhostname[0m  The provider's API hostname.
          type: str

           password  Provider's API endpoint authentication password.
          default: null
          type: str

           path  TODO needs documentation.
          default: null
          type: str

           port  The provider's API port.
          default: null
          type: int

           project  TODO needs documentation.
          default: null
          type: str

           role  TODO needs documentation.
          default: null
          type: str

           security_protocol  How SSL certificates should be used for
                              HTTPS requests.
          choices: [ssl-with-validation, ssl-with-validation-custom-ca, ssl-without-validation, non-ssl]
          default: null
          type: str

           subscription  TODO needs documentation.
          default: null
          type: str

           uid_ems  TODO needs documentation.
          default: null
          type: str

           userid  Provider's API endpoint authentication userid.
          default: null
          type: str

           validate_certs  Whether SSL certificates should be verified
                           for HTTPS requests (deprecated).
          aliases: [verify_ssl]
          default: true
          type: bool

   provider_region  The provider region name to connect to (for
                    example AWS region for Amazon).
        default: null
        type: str

   ssh_keypair  SSH key pair used for SSH connections to all hosts in
                this provider.
        default: null
        type: dict
        suboptions:

           auth_key  SSH private key.
          default: null
          type: str

           certificate_authority  TODO needs documentation.
          default: null
          type: str

           [1mhostname[0m  Director hostname.
          type: str

           password  TODO needs documentation.
          default: null
          type: str

           path  TODO needs documentation.
          default: null
          type: str

           port  TODO needs documentation.
          default: null
          type: int

           project  TODO needs documentation.
          default: null
          type: str

           role  TODO needs documentation.
          default: null
          type: str

           security_protocol  TODO needs documentation.
          choices: [ssl-with-validation, ssl-with-validation-custom-ca, ssl-without-validation, non-ssl]
          default: null
          type: str

           subscription  TODO needs documentation.
          default: null
          type: str

           uid_ems  TODO needs documentation.
          default: null
          type: str

           userid  SSH username.
          default: null
          type: str

           validate_certs  Whether certificates should be verified for
                           connections.
          aliases: [verify_ssl]
          default: true
          type: bool

   state   `absent' - provider should not exist,
           `present' - provider should be present,
           `refresh' - provider will be refreshed.
        choices: [absent, present, refresh]
        default: present
        type: str

   subscription  Microsoft Azure subscription ID.
        default: null
        type: str

   tenant_mapping_enabled  Whether to enable mapping of existing
                           tenants.
        default: false
        type: bool

   type    The provider's type.
        choices: [Openshift, Amazon, oVirt, VMware, Azure, Director, OpenStack, GCE]
        default: null
        type: str

   zone    The ManageIQ zone name that will manage the provider.
        default: default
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

[1mREQUIREMENTS:[0m  manageiq-client
        https://github.com/ManageIQ/manageiq-api-client-python/


[1mAUTHOR[0m: Daniel Korn (@dkorn)

[1mEXAMPLES:[0m
- name: Create a new provider in ManageIQ ('Hawkular' metrics)
  community.general.manageiq_provider:
    name: 'EngLab'
    type: 'OpenShift'
    state: 'present'
    provider:
      auth_key: 'topSecret'
      hostname: 'example.com'
      port: 8443
      validate_certs: true
      security_protocol: 'ssl-with-validation-custom-ca'
      certificate_authority: |
        -----BEGIN CERTIFICATE-----
        FAKECERTsdKgAwI...
        -----END CERTIFICATE-----
    metrics:
      auth_key: 'topSecret'
      role: 'hawkular'
      hostname: 'example.com'
      port: 443
      validate_certs: true
      security_protocol: 'ssl-with-validation-custom-ca'
      certificate_authority: |
        -----BEGIN CERTIFICATE-----
        FAKECERTsdKgAwI...
        -----END CERTIFICATE-----
    manageiq_connection:
      url: 'https://127.0.0.1:80'
      username: 'admin'
      password: 'password'
      validate_certs: true


- name: Update an existing provider named 'EngLab' (defaults to 'Prometheus' metrics)
  community.general.manageiq_provider:
    name: 'EngLab'
    type: 'Openshift'
    state: 'present'
    provider:
      auth_key: 'topSecret'
      hostname: 'next.example.com'
      port: 8443
      validate_certs: true
      security_protocol: 'ssl-with-validation-custom-ca'
      certificate_authority: |
        -----BEGIN CERTIFICATE-----
        FAKECERTsdKgAwI...
        -----END CERTIFICATE-----
    metrics:
      auth_key: 'topSecret'
      hostname: 'next.example.com'
      port: 443
      validate_certs: true
      security_protocol: 'ssl-with-validation-custom-ca'
      certificate_authority: |
        -----BEGIN CERTIFICATE-----
        FAKECERTsdKgAwI...
        -----END CERTIFICATE-----
    manageiq_connection:
      url: 'https://127.0.0.1'
      username: 'admin'
      password: 'password'
      validate_certs: true


- name: Delete a provider in ManageIQ
  community.general.manageiq_provider:
    name: 'EngLab'
    type: 'Openshift'
    state: 'absent'
    manageiq_connection:
      url: 'https://127.0.0.1'
      username: 'admin'
      password: 'password'
      validate_certs: true


- name: Create a new Amazon provider in ManageIQ using token authentication
  community.general.manageiq_provider:
    name: 'EngAmazon'
    type: 'Amazon'
    state: 'present'
    provider:
      hostname: 'amazon.example.com'
      userid: 'hello'
      password: 'world'
    manageiq_connection:
      url: 'https://127.0.0.1'
      token: 'VeryLongToken'
      validate_certs: true


- name: Create a new oVirt provider in ManageIQ
  community.general.manageiq_provider:
    name: 'RHEV'
    type: 'oVirt'
    state: 'present'
    provider:
      hostname: 'rhev01.example.com'
      userid: 'admin@internal'
      password: 'password'
      validate_certs: true
      certificate_authority: |
        -----BEGIN CERTIFICATE-----
        FAKECERTsdKgAwI...
        -----END CERTIFICATE-----
    metrics:
      hostname: 'metrics.example.com'
      path: 'ovirt_engine_history'
      userid: 'user_id_metrics'
      password: 'password_metrics'
      validate_certs: true
      certificate_authority: |
        -----BEGIN CERTIFICATE-----
        FAKECERTsdKgAwI...
        -----END CERTIFICATE-----
    manageiq_connection:
      url: 'https://127.0.0.1'
      username: 'admin'
      password: 'password'
      validate_certs: true

- name: Create a new VMware provider in ManageIQ
  community.general.manageiq_provider:
    name: 'EngVMware'
    type: 'VMware'
    state: 'present'
    provider:
      hostname: 'vcenter.example.com'
      host_default_vnc_port_start: 5800
      host_default_vnc_port_end: 5801
      userid: 'root'
      password: 'password'
    manageiq_connection:
      url: 'https://127.0.0.1'
      token: 'VeryLongToken'
      validate_certs: true

- name: Create a new Azure provider in ManageIQ
  community.general.manageiq_provider:
    name: 'EngAzure'
    type: 'Azure'
    provider_region: 'northeurope'
    subscription: 'e272bd74-f661-484f-b223-88dd128a4049'
    azure_tenant_id: 'e272bd74-f661-484f-b223-88dd128a4048'
    state: 'present'
    provider:
      hostname: 'azure.example.com'
      userid: 'e272bd74-f661-484f-b223-88dd128a4049'
      password: 'password'
    manageiq_connection:
      url: 'https://cf-6af0.rhpds.opentlc.com'
      username: 'admin'
      password: 'password'
      validate_certs: true

- name: Create a new OpenStack Director provider in ManageIQ with rsa keypair
  community.general.manageiq_provider:
    name: 'EngDirector'
    type: 'Director'
    api_version: 'v3'
    state: 'present'
    provider:
      hostname: 'director.example.com'
      userid: 'admin'
      password: 'password'
      security_protocol: 'ssl-with-validation'
      validate_certs: 'true'
      certificate_authority: |
        -----BEGIN CERTIFICATE-----
        FAKECERTsdKgAwI...
        -----END CERTIFICATE-----
    ssh_keypair:
      hostname: director.example.com
      userid: heat-admin
      auth_key: 'SecretSSHPrivateKey'

- name: Create a new OpenStack provider in ManageIQ with amqp metrics
  community.general.manageiq_provider:
    name: 'EngOpenStack'
    type: 'OpenStack'
    api_version: 'v3'
    state: 'present'
    provider_region: 'europe'
    tenant_mapping_enabled: 'False'
    keystone_v3_domain_id: 'mydomain'
    provider:
      hostname: 'openstack.example.com'
      userid: 'admin'
      password: 'password'
      security_protocol: 'ssl-with-validation'
      validate_certs: 'true'
      certificate_authority: |
        -----BEGIN CERTIFICATE-----
        FAKECERTsdKgAwI...
        -----END CERTIFICATE-----
    metrics:
      role: amqp
      hostname: 'amqp.example.com'
      security_protocol: 'non-ssl'
      port: 5666
      userid: admin
      password: password


- name: Create a new GCE provider in ManageIQ
  community.general.manageiq_provider:
    name: 'EngGoogle'
    type: 'GCE'
    provider_region: 'europe-west1'
    project: 'project1'
    state: 'present'
    provider:
      hostname: 'gce.example.com'
      auth_key: 'google_json_key'
      validate_certs: 'false'

