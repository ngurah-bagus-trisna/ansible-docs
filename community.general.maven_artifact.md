> MODULE [1mcommunity.general.maven_artifact[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/maven_artifact.py)

  Downloads an artifact from a maven repository given the maven
  coordinates provided to the module.
  Can retrieve snapshots or release versions of the artifact and will
  resolve the latest available version if one is not available.

[1mOPTIONS[0m (red indicates it is required):

   [1martifact_id[0m  The maven artifactId coordinate.
        type: str

   attributes  The attributes the resulting filesystem object should
               have.
               To get supported flags look at the man page for
               `chattr' on the target system.
               This string should contain the attributes in the same
               order as the one displayed by `lsattr'.
               The `=' operator is assumed as default, otherwise `+'
               or `-' operators need to be included in the string.
        aliases: [attr]
        default: null
        type: str

   checksum_alg  If `md5', checksums will use the MD5 algorithm. This
                 is the default.
                 If `sha1', checksums will use the SHA1 algorithm.
                 This can be used on systems configured to use
                 FIPS-compliant algorithms, since MD5 will be blocked
                 on such systems.
        choices: [md5, sha1]
        default: md5
        type: str

   classifier  The maven classifier coordinate.
        default: ''
        type: str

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

   [1mdest[0m    The path where the artifact should be written to.
           If file mode or ownerships are specified and destination
           path already exists, they affect the downloaded file.
        type: path

   directory_mode  Filesystem permission mode applied recursively to
                   `dest' when it is a directory.
        default: null
        type: str

   extension  The maven type/extension coordinate.
        default: jar
        type: str

   force_basic_auth  `httplib2', the library used by the URI module
                     only sends authentication information when a
                     webservice responds to an initial request with a
                     401 status. Since some basic auth services do not
                     properly send a 401, logins will fail. This
                     option forces the sending of the Basic
                     authentication header upon initial request.
        default: false
        type: bool

   group   Name of the group that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current group of the
           current user unless you are root, in which case it can
           preserve the previous ownership.
        default: null
        type: str

   [1mgroup_id[0m  The Maven groupId coordinate.
        type: str

   headers  Add custom HTTP headers to a request in hash/dict format.
        default: null
        type: dict

   keep_name  If `true', the downloaded artifact's name is preserved,
              in other words the version number remains part of it.
              This option only has effect when `dest' is a directory
              and `version' is set to `latest' or `version_by_spec' is
              defined.
        default: false
        type: bool

   mode    The permissions the resulting filesystem object should
           have.
           For those used to `/usr/bin/chmod' remember that modes are
           actually octal numbers. You must give Ansible enough
           information to parse them correctly. For consistent
           results, quote octal numbers (for example, `'644'' or
           `'1777'') so Ansible receives a string and can do its own
           conversion from string into number. Adding a leading zero
           (for example, `0755') works sometimes, but can fail in
           loops and some other circumstances.
           Giving Ansible a number without following either of these
           rules will end up with a decimal number which will have
           unexpected results.
           As of Ansible 1.8, the mode may be specified as a symbolic
           mode (for example, `u+rwx' or `u=rw,g=r,o=r').
           If `mode' is not specified and the destination filesystem
           object [1mdoes not[0m exist, the default `umask' on the
           system will be used when setting the mode for the newly
           created filesystem object.
           If `mode' is not specified and the destination filesystem
           object [1mdoes[0m exist, the mode of the existing
           filesystem object will be used.
           Specifying `mode' is the best way to ensure filesystem
           objects are created with the correct permissions. See
           CVE-2020-1736 for further details.
        default: null
        type: raw

   owner   Name of the user that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current user unless you
           are root, in which case it can preserve the previous
           ownership.
           Specifying a numeric username will be assumed to be a user
           ID and not a username. Avoid numeric usernames to avoid
           this confusion.
        default: null
        type: str

   password  The password to authenticate with to the Maven
             Repository. Use AWS secret access key of the repository
             is hosted on S3.
        aliases: [aws_secret_access_key]
        default: null
        type: str

   repository_url  The URL of the Maven Repository to download from.
                   Use `s3://...' if the repository is hosted on
                   Amazon S3.
                   Use `file://...' if the repository is local.
        default: https://repo1.maven.org/maven2
        type: str

   selevel  The level part of the SELinux filesystem object context.
            This is the MLS/MCS attribute, sometimes known as the
            `range'.
            When set to `_default', it will use the `level' portion of
            the policy if available.
        default: null
        type: str

   serole  The role part of the SELinux filesystem object context.
           When set to `_default', it will use the `role' portion of
           the policy if available.
        default: null
        type: str

   setype  The type part of the SELinux filesystem object context.
           When set to `_default', it will use the `type' portion of
           the policy if available.
        default: null
        type: str

   seuser  The user part of the SELinux filesystem object context.
           By default it uses the `system' policy, where applicable.
           When set to `_default', it will use the `user' portion of
           the policy if available.
        default: null
        type: str

   state   The desired state of the artifact.
        choices: [present, absent]
        default: present
        type: str

   timeout  Specifies a timeout in seconds for the connection attempt.
        default: 10
        type: int

   unredirected_headers  A list of headers that should not be included
                         in the redirection. This headers are sent to
                         the `fetch_url' function.
                         On ansible-core version 2.12 or later, the
                         default of this option is `[Authorization,
                         Cookie]'.
                         Useful if the redirection URL does not need
                         to have sensitive headers in the request.
                         Requires ansible-core version 2.12 or later.
        default: null
        elements: str
        type: list

   unsafe_writes  Influence when to use atomic operation to prevent
                  data corruption or inconsistent reads from the
                  target filesystem object.
                  By default this module uses atomic operations to
                  prevent data corruption or inconsistent reads from
                  the target filesystem objects, but sometimes systems
                  are configured or just broken in ways that prevent
                  this. One example is docker mounted filesystem
                  objects, which cannot be updated atomically from
                  inside the container and can only be written in an
                  unsafe manner.
                  This option allows Ansible to fall back to unsafe
                  methods of updating filesystem objects when atomic
                  operations fail (however, it doesn't force Ansible
                  to perform unsafe writes).
                  IMPORTANT! Unsafe writes are subject to race
                  conditions and can lead to data corruption.
        default: false
        type: bool

   username  The username to authenticate as to the Maven Repository.
             Use AWS secret key of the repository is hosted on S3.
        aliases: [aws_secret_key]
        default: null
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be set to `false' when no other
                   option exists.
        default: true
        type: bool

   verify_checksum  If `never', the MD5/SHA1 checksum will never be
                    downloaded and verified.
                    If `download', the MD5/SHA1 checksum will be
                    downloaded and verified only after artifact
                    download. This is the default.
                    If `change', the MD5/SHA1 checksum will be
                    downloaded and verified if the destination already
                    exist, to verify if they are identical. This was
                    the behaviour before 2.6. Since it downloads the
                    checksum before (maybe) downloading the artifact,
                    and since some repository software, when acting as
                    a proxy/cache, return a 404 error if the artifact
                    has not been cached yet, it may fail unexpectedly.
                    If you still need it, you should consider using
                    `always' instead - if you deal with a checksum, it
                    is better to use it to verify integrity after
                    download.
                    `always' combines `download' and `change'.
        choices: [never, download, change, always]
        default: download
        type: str

   version  The maven version coordinate.
            Mutually exclusive with `version_by_spec'.
        default: null
        type: str

   version_by_spec  The maven dependency version ranges.
                    See supported version ranges on
                    https://cwiki.apache.org/confluence/display/MAVENOLD/Dependency+Mediation+and+Conflict+Resolution.
                    The range type `(,1.0],[1.2,)' and `(,1.1),(1.1,)'
                    is not supported.
                    Mutually exclusive with `version'.
        default: null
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

[1mREQUIREMENTS:[0m  lxml, boto if using a S3 repository (`s3://...')


[1mAUTHOR[0m: Chris Schmidt (@chrisisbeef)

[1mEXAMPLES:[0m
- name: Download the latest version of the JUnit framework artifact from Maven Central
  community.general.maven_artifact:
    group_id: junit
    artifact_id: junit
    dest: /tmp/junit-latest.jar

- name: Download JUnit 4.11 from Maven Central
  community.general.maven_artifact:
    group_id: junit
    artifact_id: junit
    version: 4.11
    dest: /tmp/junit-4.11.jar

- name: Download an artifact from a private repository requiring authentication
  community.general.maven_artifact:
    group_id: com.company
    artifact_id: library-name
    repository_url: 'https://repo.company.com/maven'
    username: user
    password: pass
    dest: /tmp/library-name-latest.jar

- name: Download an artifact from a private repository requiring certificate authentication
  community.general.maven_artifact:
    group_id: com.company
    artifact_id: library-name
    repository_url: 'https://repo.company.com/maven'
    client_cert: /path/to/cert.pem
    client_key: /path/to/key.pem
    dest: /tmp/library-name-latest.jar

- name: Download a WAR File to the Tomcat webapps directory to be deployed
  community.general.maven_artifact:
    group_id: com.company
    artifact_id: web-app
    extension: war
    repository_url: 'https://repo.company.com/maven'
    dest: /var/lib/tomcat7/webapps/web-app.war

- name: Keep a downloaded artifact's name, i.e. retain the version
  community.general.maven_artifact:
    version: latest
    artifact_id: spring-core
    group_id: org.springframework
    dest: /tmp/
    keep_name: true

- name: Download the latest version of the JUnit framework artifact from Maven local
  community.general.maven_artifact:
    group_id: junit
    artifact_id: junit
    dest: /tmp/junit-latest.jar
    repository_url: "file://{{ lookup('env','HOME') }}/.m2/repository"

- name: Download the latest version between 3.8 and 4.0 (exclusive) of the JUnit framework artifact from Maven Central
  community.general.maven_artifact:
    group_id: junit
    artifact_id: junit
    version_by_spec: "[3.8,4.0)"
    dest: /tmp/

