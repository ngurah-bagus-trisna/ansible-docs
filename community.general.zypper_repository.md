> MODULE [1mcommunity.general.zypper_repository[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/zypper_repository.py)

  Add or remove Zypper repositories on SUSE and openSUSE.

[1mOPTIONS[0m (red indicates it is required):

   auto_import_keys  Automatically import the gpg signing key of the
                     new or changed repository.
                     Has an effect only if `state=present'. Has no
                     effect on existing (unchanged) repositories or in
                     combination with `state=absent'.
                     Implies `runrefresh'.
                     Only works with `.repo' files if `name' is given
                     explicitly.
        default: false
        type: bool

   autorefresh  Enable autorefresh of the repository.
        aliases: [refresh]
        default: true
        type: bool

   description  A description of the repository.
        default: null
        type: str

   disable_gpg_check  Whether to disable GPG signature checking of all
                      packages. Has an effect only if `state=present'.
                      Needs `zypper' version >= 1.6.2.
        default: false
        type: bool

   enabled  Set repository to enabled (or disabled).
        default: true
        type: bool

   name    A name for the repository. Not required when adding
           repofiles.
        default: null
        type: str

   overwrite_multiple  Overwrite multiple repository entries, if
                       repositories with both name and URL already
                       exist.
        default: false
        type: bool

   priority  Set priority of repository. Packages are always installed
             from the repository with the smallest priority number.
             Needs `zypper' version >= 1.12.25.
        default: null
        type: int

   repo    URI of the repository or full path of a `.repo' file.
           Required when `state=present'.
        default: null
        type: str

   runrefresh  Refresh the package list of the given repository.
               Can be used with `repo=*' to refresh all repositories.
        default: false
        type: bool

   state   Whether the repository should exist or not.
           A source string state.
        choices: [absent, present]
        default: present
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

[1mREQUIREMENTS:[0m  zypper >= 1.0  # included in openSUSE >= 11.1 or
        SUSE Linux Enterprise Server/Desktop >= 11.0,
        python-xml


[1mAUTHOR[0m: Matthias Vogelgesang (@matze)

[1mEXAMPLES:[0m
- name: Add NVIDIA repository for graphics drivers
  community.general.zypper_repository:
    name: nvidia-repo
    repo: 'ftp://download.nvidia.com/opensuse/12.2'
    state: present

- name: Remove NVIDIA repository
  community.general.zypper_repository:
    name: nvidia-repo
    repo: 'ftp://download.nvidia.com/opensuse/12.2'
    state: absent

- name: Add python development repository
  community.general.zypper_repository:
    repo: 'http://download.opensuse.org/repositories/devel:/languages:/python/SLE_11_SP3/devel:languages:python.repo'

- name: Refresh all repos
  community.general.zypper_repository:
    repo: '*'
    runrefresh: true

- name: Add a repo and add its gpg key
  community.general.zypper_repository:
    repo: 'http://download.opensuse.org/repositories/systemsmanagement/openSUSE_Leap_42.1/'
    auto_import_keys: true

- name: Force refresh of a repository
  community.general.zypper_repository:
    repo: 'http://my_internal_ci_repo/repo'
    name: my_ci_repo
    state: present
    runrefresh: true

