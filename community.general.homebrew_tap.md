> MODULE [1mcommunity.general.homebrew_tap[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/homebrew_tap.py)

  Tap external Homebrew repositories.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    The GitHub user/organization repository to tap.
        aliases: [tap]
        elements: str
        type: list

   path    A `:' separated list of paths to search for `brew'
           executable.
        default: /usr/local/bin:/opt/homebrew/bin:/home/linuxbrew/.linuxbrew/bin
        type: path

   state   State of the repository.
        choices: [present, absent]
        default: present
        type: str

   url     The optional git URL of the repository to tap. The URL is
           not assumed to be on GitHub, and the protocol does not have
           to be HTTP. Any location and protocol that git can handle
           is fine.
           `name' option may not be a list of multiple taps (but a
           single tap instead) when this option is provided.
        default: null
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

[1mREQUIREMENTS:[0m  homebrew


[1mAUTHOR[0m: Indrajit Raychaudhuri (@indrajitr), Daniel Jaouen (@danieljaouen)

[1mEXAMPLES:[0m
- name: Tap a Homebrew repository, state present
  community.general.homebrew_tap:
    name: homebrew/dupes

- name: Tap a Homebrew repository, state absent
  community.general.homebrew_tap:
    name: homebrew/dupes
    state: absent

- name: Tap a Homebrew repository, state present
  community.general.homebrew_tap:
    name: homebrew/dupes,homebrew/science
    state: present

- name: Tap a Homebrew repository using url, state present
  community.general.homebrew_tap:
    name: telemachus/brew
    url: 'https://bitbucket.org/telemachus/brew'

