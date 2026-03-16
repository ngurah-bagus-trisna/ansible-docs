> MODULE [1mansible.builtin.deb822_repository[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/deb822_repository.py)

  Add and remove deb822 formatted repositories in Debian based
  distributions.

[1mOPTIONS[0m (red indicates it is required):

   allow_downgrade_to_insecure  Allow downgrading a package that was
                                previously authenticated but is no
                                longer authenticated.
        default: null
        type: bool

   allow_insecure  Allow insecure repositories.
        default: null
        type: bool

   allow_weak  Allow repositories signed with a key using a weak
               digest algorithm.
        default: null
        type: bool

   architectures  Architectures to search within repository.
        default: null
        elements: str
        type: list

   by_hash  Controls if APT should try to acquire indexes via a URI
            constructed from a hashsum of the expected file instead of
            using the well-known stable filename of the index.
        default: null
        type: bool

   check_date  Controls if APT should consider the machine's time
               correct and hence perform time related checks, such as
               verifying that a Release file is not from the future.
        default: null
        type: bool

   check_valid_until  Controls if APT should try to detect replay
                      attacks.
        default: null
        type: bool

   components  Components specify different sections of one
               distribution version present in a `Suite'.
        default: null
        elements: str
        type: list

   date_max_future  Controls how far from the future a repository may
                    be.
        default: null
        type: int

   enabled  Tells APT whether the source is enabled or not.
        default: null
        type: bool

   inrelease_path  Determines the path to the `InRelease' file,
                   relative to the normal position of an `InRelease'
                   file.
        default: null
        type: str

   install_python_debian  Whether to automatically try to install the
                          Python `debian' library or not, if it is not
                          already installed. Without this library, the
                          module does not work. - Runs `apt install
                          python3-debian'. - Only works with the
                          system Python. If you are using a Python on
                          the remote that is not the system Python,
                          set `install_python_debian=false' and ensure
                          that the Python `debian' library for your
                          Python version is installed some other way.
        default: false
        type: bool

   languages  Defines which languages information such as translated
              package descriptions should be downloaded.
        default: null
        elements: str
        type: list

   mode    The octal mode for newly created files in `sources.list.d'.
        default: '0644'
        type: raw

   [1mname[0m    Name of the repo. Specifically used for `X-Repolib-Name'
           and in naming the repository and signing key files.
        type: str

   pdiffs  Controls if APT should try to use `PDiffs' to update old
           indexes instead of downloading the new indexes entirely.
        default: null
        type: bool

   signed_by  Either a URL to a GPG key, absolute path to a keyring
              file, one or more fingerprints of keys either in the
              `trusted.gpg' keyring or in the keyrings in the
              `trusted.gpg.d/' directory, or an ASCII armored GPG
              public key block.
        default: null
        type: str

   state   A source string state.
        choices: [absent, present]
        default: present
        type: str

   suites  Suite can specify an exact path in relation to the URI(s)
           provided, in which case the Components: must be omitted and
           suite must end with a slash (`/'). Alternatively, it may
           take the form of a distribution version (for example a
           version codename like `disco' or `artful'). If the suite
           does not specify a path, at least one component must be
           present.
        default: null
        elements: str
        type: list

   targets  Defines which download targets apt will try to acquire
            from this source.
        default: null
        elements: str
        type: list

   trusted  Decides if a source is considered trusted or if warnings
            should be raised before, for example packages are
            installed from this source.
        default: null
        type: bool

   types   Which types of packages to look for from a given source;
           either binary `deb' or source code `deb-src'.
        choices: [deb, deb-src]
        default: [deb]
        elements: str
        type: list

   uris    The URIs must specify the base of the Debian distribution
           archive, from which APT finds the information it needs.
        default: null
        elements: str
        type: list

[1mNOTES:[0m
      * This module will not automatically update caches, call
        the ansible.builtin.apt module based on the changed
        state.

[1mREQUIREMENTS:[0m  python3-debian / python-debian


[1mAUTHOR[0m: Ansible Core Team (@ansible)

[1mEXAMPLES:[0m
- name: Add debian repo
  deb822_repository:
    name: debian
    types: deb
    uris: http://deb.debian.org/debian
    suites: stretch
    components:
      - main
      - contrib
      - non-free

- name: Add debian repo with key
  deb822_repository:
    name: debian
    types: deb
    uris: https://deb.debian.org
    suites: stable
    components:
      - main
      - contrib
      - non-free
    signed_by: |-
      -----BEGIN PGP PUBLIC KEY BLOCK-----

      mDMEYCQjIxYJKwYBBAHaRw8BAQdAD/P5Nvvnvk66SxBBHDbhRml9ORg1WV5CvzKY
      CuMfoIS0BmFiY2RlZoiQBBMWCgA4FiEErCIG1VhKWMWo2yfAREZd5NfO31cFAmAk
      IyMCGyMFCwkIBwMFFQoJCAsFFgIDAQACHgECF4AACgkQREZd5NfO31fbOwD6ArzS
      dM0Dkd5h2Ujy1b6KcAaVW9FOa5UNfJ9FFBtjLQEBAJ7UyWD3dZzhvlaAwunsk7DG
      3bHcln8DMpIJVXht78sL
      =IE0r
      -----END PGP PUBLIC KEY BLOCK-----

- name: Add repo using key from URL
  deb822_repository:
    name: example
    types: deb
    uris: https://download.example.com/linux/ubuntu
    suites: '{{ ansible_distribution_release }}'
    components: stable
    architectures: amd64
    signed_by: https://download.example.com/linux/ubuntu/gpg

[1mRETURN VALUES:[0m

   dest    Path to the repository file
        returned: always
        sample: /etc/apt/sources.list.d/focal-archive.sources
        type: str

   key_filename  Path to the signed_by key file
        returned: always
        sample: /etc/apt/keyrings/debian.gpg
        type: str

   repo    A source string for the repository
        returned: always
        sample: "X-Repolib-Name: debian\nTypes: deb\nURIs: https://deb.debian.org\nSuites:
          stable\nComponents: main contrib non-free\nSigned-By:\n    -----BEGIN PGP PUBLIC
          KEY BLOCK-----\n    .\n    mDMEYCQjIxYJKwYBBAHaRw8BAQdAD/P5Nvvnvk66SxBBHDbhRml9ORg1WV5CvzKY\n
          \   CuMfoIS0BmFiY2RlZoiQBBMWCgA4FiEErCIG1VhKWMWo2yfAREZd5NfO31cFAmAk\n    IyMCGyMFCwkIBwMFFQoJCAsFFgIDAQACHgECF4AACgkQREZd5NfO31fbOwD6ArzS\n
          \   dM0Dkd5h2Ujy1b6KcAaVW9FOa5UNfJ9FFBtjLQEBAJ7UyWD3dZzhvlaAwunsk7DG\n    3bHcln8DMpIJVXht78sL\n
          \   =IE0r\n    -----END PGP PUBLIC KEY BLOCK-----\n"
        type: str

