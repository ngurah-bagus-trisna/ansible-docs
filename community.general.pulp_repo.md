> MODULE [1mcommunity.general.pulp_repo[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pulp_repo.py)

  Add or remove Pulp repos from a remote host.
  Note, this is for Pulp 2 only.

[1mOPTIONS[0m (red indicates it is required):

   add_export_distributor  Whether or not to add the export
                           distributor to new `rpm' repositories.
        default: false
        type: bool

   client_cert  PEM formatted certificate chain file to be used for
                SSL client authentication.
                This file can also include the key as well, and if the
                key is included, `client_key' is not required.
        default: null
        type: path

   client_key  PEM formatted file that contains your private key to be
               used for SSL client authentication.
               If `client_cert' contains both the certificate and key,
               this option is not required.
        default: null
        type: path

   feed    Upstream feed URL to receive updates from.
        default: null
        type: str

   feed_ca_cert  CA certificate string used to validate the feed
                 source SSL certificate. This can be the file content
                 or the path to the file.
        aliases: [importer_ssl_ca_cert]
        default: null
        type: str

   feed_client_cert  Certificate used as the client certificate when
                     synchronizing the repository. This is used to
                     communicate authentication information to the
                     feed source. The value to this option must be the
                     full path to the certificate. The specified file
                     may be the certificate itself or a single file
                     containing both the certificate and private key.
                     This can be the file content or the path to the
                     file.
        aliases: [importer_ssl_client_cert]
        default: null
        type: str

   feed_client_key  Private key to the certificate specified in
                    `feed_client_cert', assuming it is not included in
                    the certificate file itself. This can be the file
                    content or the path to the file.
        aliases: [importer_ssl_client_key]
        default: null
        type: str

   force   If `yes' do not get a cached copy.
        default: false
        type: bool

   force_basic_auth  `httplib2', the library used by the
                     ansible.builtin.uri module only sends
                     authentication information when a webservice
                     responds to an initial request with a 401 status.
                     Since some basic auth services do not properly
                     send a 401, logins will fail. This option forces
                     the sending of the Basic authentication header
                     upon initial request.
        default: false
        type: bool

   generate_sqlite  Boolean flag to indicate whether sqlite files
                    should be generated during a repository publish.
        default: false
        type: bool

   http_agent  Header to identify as, generally appears in web server
               logs.
        default: ansible-httpget
        type: str

   [1mname[0m    Name of the repo to add or remove. This correlates to
           repo-id in Pulp.
        aliases: [repo]
        type: str

   proxy_host  Proxy URL setting for the pulp repository importer.
               This is in the format `scheme://host'.
        default: null
        type: str

   proxy_password  Proxy password for the pulp repository importer.
        default: null
        type: str

   proxy_port  Proxy port setting for the pulp repository importer.
        default: null
        type: str

   proxy_username  Proxy username for the pulp repository importer.
        default: null
        type: str

   publish_distributor  Distributor to use when `state=publish'. The
                        default is to publish all distributors.
        default: null
        type: str

   pulp_host  URL of the pulp server to connect to.
        default: https://127.0.0.1
        type: str

   relative_url  Relative URL for the local repository. It's required
                 when state=present.
        default: null
        type: str

   repo_type  Repo plugin type to use (that is, `rpm', `docker').
        default: rpm
        type: str

   repoview  Whether to generate repoview files for a published
             repository. Setting this to `true' automatically
             activates `generate_sqlite'.
        default: false
        type: bool

   serve_http  Make the repo available over HTTP.
        default: false
        type: bool

   serve_https  Make the repo available over HTTPS.
        default: true
        type: bool

   state   The repo state. A state of `sync' will queue a sync of the
           repo. This is asynchronous but not delayed like a scheduled
           sync. A state of `publish' will use the repository's
           distributor to publish the content.
        choices: [present, absent, sync, publish]
        default: present
        type: str

   url     HTTP, HTTPS, or FTP URL in the form
           (http|https|ftp)://[user[:pass]]@host.domain[:port]/path
        default: null
        type: str

   url_password  The password for use in HTTP basic authentication to
                 the pulp API. If the `url_username' parameter is not
                 specified, the `url_password' parameter will not be
                 used.
        default: null
        type: str

   url_username  The username for use in HTTP basic authentication to
                 the pulp API.
        default: null
        type: str

   use_gssapi  Use GSSAPI to perform the authentication, typically
               this is for Kerberos or Kerberos through Negotiate
               authentication.
               Requires the Python library gssapi
               <https://github.com/pythongssapi/python-gssapi> to be
               installed.
               Credentials for GSSAPI can be specified with
               `url_username'/`url_password' or with the GSSAPI env
               var `KRB5CCNAME' that specified a custom Kerberos
               credential cache.
               NTLM authentication is [1mnot[0m supported even if
               the GSSAPI mech for NTLM has been installed.
        default: false
        type: bool

   use_proxy  If `no', it will not use a proxy, even if one is defined
              in an environment variable on the target hosts.
        default: true
        type: bool

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: true
        type: bool

   wait_for_completion  Wait for asynchronous tasks to complete before
                        returning.
        default: false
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

[1mNOTES:[0m
      * This module can currently only create distributors and
        importers on rpm repositories. Contributions to support
        other repo types are welcome.

[1mAUTHOR[0m: Joe Adams (@sysadmind)

[1mEXAMPLES:[0m
- name: Create a new repo with name 'my_repo'
  community.general.pulp_repo:
    name: my_repo
    relative_url: my/repo
    state: present

- name: Create a repo with a feed and a relative URL
  community.general.pulp_repo:
    name: my_centos_updates
    repo_type: rpm
    feed: http://mirror.centos.org/centos/6/updates/x86_64/
    relative_url: centos/6/updates
    url_username: admin
    url_password: admin
    force_basic_auth: true
    state: present

- name: Remove a repo from the pulp server
  community.general.pulp_repo:
    name: my_old_repo
    repo_type: rpm
    state: absent

[1mRETURN VALUES:[0m

   repo    Name of the repo that the action was performed on.
        returned: success
        sample: my_repo
        type: str

