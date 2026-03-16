> MODULE [1mansible.builtin.apt_repository[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/apt_repository.py)

  Add or remove an APT repositories in Ubuntu and Debian.

[1mOPTIONS[0m (red indicates it is required):

   codename  Override the distribution codename to use for PPA
             repositories. Should usually only be set when working
             with a PPA on a non-Ubuntu target (for example, Debian or
             Mint).
        default: null
        type: str

   filename  Sets the name of the source list file in
             `sources.list.d'. Defaults to a file name based on the
             repository source url. The `.list' extension will be
             automatically added.
        default: null
        type: str

   install_python_apt  Whether to automatically try to install the
                       Python apt library or not, if it is not already
                       installed. Without this library, the module
                       does not work.
                       Runs `apt-get install python3-apt'.
                       Only works with the system Python. If you are
                       using a Python on the remote that is not the
                       system Python, set `install_python_apt=false'
                       and ensure that the Python apt library for your
                       Python version is installed some other way.
        default: true
        type: bool

   mode    The octal mode for newly created files in `sources.list.d'.
           Default is what system uses (probably 0644).
        default: null
        type: raw

   [1mrepo[0m    A source string for the repository.
        type: str

   state   A source string state.
        choices: [absent, present]
        default: present
        type: str

   update_cache  Run the equivalent of `apt-get update' when a change
                 occurs. Cache updates are run after making changes.
        aliases: [update-cache]
        default: 'yes'
        type: bool

   update_cache_retries  Amount of retries if the cache update fails.
                         Also see `update_cache_retry_max_delay'.
        default: 5
        type: int

   update_cache_retry_max_delay  Use an exponential backoff delay for
                                 each retry (see
                                 `update_cache_retries') up to this
                                 max delay in seconds.
        default: 12
        type: int

   validate_certs  If `false', SSL certificates for the target repo
                   will not be validated. This should only be used on
                   personally controlled sites using self-signed
                   certificates.
        default: 'yes'
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: debian
        support: N/A

[1mNOTES:[0m
      * This module supports Debian Squeeze (version 6) as well
        as its successors and derivatives.

[1mSEE ALSO:[0m
      * Module ansible.builtin.deb822_repository
           The official documentation on the
           ansible.builtin.deb822_repository module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/deb822_repository_module.html

[1mREQUIREMENTS:[0m  python3-apt, apt-key or gpg


[1mAUTHOR[0m: Alexander Saltanov (@sashka)

[1mEXAMPLES:[0m
- name: Add specified repository into sources list
  ansible.builtin.apt_repository:
    repo: deb http://archive.canonical.com/ubuntu hardy partner
    state: present

- name: Add specified repository into sources list using specified filename
  ansible.builtin.apt_repository:
    repo: deb http://dl.google.com/linux/chrome/deb/ stable main
    state: present
    filename: google-chrome

- name: Add source repository into sources list
  ansible.builtin.apt_repository:
    repo: deb-src http://archive.canonical.com/ubuntu hardy partner
    state: present

- name: Remove specified repository from sources list
  ansible.builtin.apt_repository:
    repo: deb http://archive.canonical.com/ubuntu hardy partner
    state: absent

- name: Add nginx stable repository from PPA and install its signing key on Ubuntu target
  ansible.builtin.apt_repository:
    repo: ppa:nginx/stable

- name: Add nginx stable repository from PPA and install its signing key on Debian target
  ansible.builtin.apt_repository:
    repo: 'ppa:nginx/stable'
    codename: trusty

- name: One way to avoid apt_key once it is removed from your distro
  block:
    - name: somerepo |no apt key
      ansible.builtin.get_url:
        url: https://download.example.com/linux/ubuntu/gpg
        dest: /etc/apt/keyrings/somerepo.asc

    - name: somerepo | apt source
      ansible.builtin.apt_repository:
        repo: "deb [arch=amd64 signed-by=/etc/apt/keyrings/somerepo.asc] https://download.example.com/linux/ubuntu {{ ansible_distribution_release }} stable"
        state: present

[1mRETURN VALUES:[0m

   repo    A source string for the repository
        returned: always
        sample: deb https://artifacts.elastic.co/packages/6.x/apt stable main
        type: str

   sources_added  List of sources added
        returned: success, sources were added
        sample: [/etc/apt/sources.list.d/artifacts_elastic_co_packages_6_x_apt.list]
        type: list

   sources_removed  List of sources removed
        returned: success, sources were removed
        sample: [/etc/apt/sources.list.d/artifacts_elastic_co_packages_6_x_apt.list]
        type: list

