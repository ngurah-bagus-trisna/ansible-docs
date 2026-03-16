> MODULE [1mcommunity.general.sorcery[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sorcery.py)

  Manages "spells" on Source Mage GNU/Linux using [4msorcery[0m
  toolchain.

[1mOPTIONS[0m (red indicates it is required):

   cache_valid_time  Time in seconds to invalidate grimoire collection
                     on update.
                     Especially useful for SCM and rsync grimoires.
                     Makes sense only in pair with `update_cache'.
        default: 0
        type: int

   depends  Comma-separated list of _optional_ dependencies to build a
            spell (or make sure it is built) with; use `+'/`-' in
            front of dependency to turn it on/off (`+' is optional
            though).
            This option is ignored if `name' parameter is equal to `*'
            or contains more than one spell.
            Providers must be supplied in the form recognized by
            Sorcery, for example '`openssl(SSL)''.
        default: null
        type: str

   name    Name of the spell or grimoire.
           Multiple names can be given, separated by commas.
           Special value `*' in conjunction with states `latest' or
           `rebuild' will update or rebuild the whole system
           respectively.
           The alias `grimoire' was added in community.general 7.3.0.
        aliases: [spell, grimoire]
        default: null
        elements: str
        type: list

   repository  Repository location.
               If specified, `name' represents grimoire(s) instead of
               spell(s).
               Special value `*' will pull grimoire from the official
               location.
               Only single item in `name' in conjunction with `*' can
               be used.
               `state=absent' must be used with a special value `*'.
        default: null
        type: str

   state   Whether to cast, dispel or rebuild a package.
           State `cast' is an equivalent of `present', not `latest'.
           State `rebuild' implies cast of all specified spells, not
           only those existed before.
        choices: [present, latest, absent, cast, dispelled, rebuild]
        default: present
        type: str

   update  Whether or not to update sorcery scripts at the very first
           stage.
        default: false
        type: bool

   update_cache  Whether or not to update grimoire collection before
                 casting spells.
        aliases: [update_codex]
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
      * When all three components are selected, the update goes
        by the sequence -- Sorcery -> Grimoire(s) -> Spell(s);
        you cannot override it.
      * Grimoire handling is supported since community.general
        7.3.0.

[1mREQUIREMENTS:[0m  bash


[1mAUTHOR[0m: Vlad Glagolev (@vaygr)

[1mEXAMPLES:[0m
- name: Make sure spell foo is installed
  community.general.sorcery:
    spell: foo
    state: present

- name: Make sure spells foo, bar and baz are removed
  community.general.sorcery:
    spell: foo,bar,baz
    state: absent

- name: Make sure spell foo with dependencies bar and baz is installed
  community.general.sorcery:
    spell: foo
    depends: bar,baz
    state: present

- name: Make sure spell foo with bar and without baz dependencies is installed
  community.general.sorcery:
    spell: foo
    depends: +bar,-baz
    state: present

- name: Make sure spell foo with libressl (providing SSL) dependency is installed
  community.general.sorcery:
    spell: foo
    depends: libressl(SSL)
    state: present

- name: Make sure spells with/without required dependencies (if any) are installed
  community.general.sorcery:
    name: "{{ item.spell }}"
    depends: "{{ item.depends | default(None) }}"
    state: present
  loop:
    - {spell: 'vifm', depends: '+file,-gtk+2'}
    - {spell: 'fwknop', depends: 'gpgme'}
    - {spell: 'pv,tnftp,tor'}

- name: Install the latest version of spell foo using regular glossary
  community.general.sorcery:
    name: foo
    state: latest

- name: Rebuild spell foo
  community.general.sorcery:
    spell: foo
    state: rebuild

- name: Rebuild the whole system, but update Sorcery and Codex first
  community.general.sorcery:
    spell: '*'
    state: rebuild
    update: true
    update_cache: true

- name: Refresh the grimoire collection if it is 1 day old using native sorcerous alias
  community.general.sorcery:
    update_codex: true
    cache_valid_time: 86400

- name: Make sure stable grimoire is present
  community.general.sorcery:
    name: stable
    repository: '*'
    state: present

- name: Make sure binary and stable-rc grimoires are removed
  community.general.sorcery:
    grimoire: binary,stable-rc
    repository: '*'
    state: absent

- name: Make sure games grimoire is pulled from rsync
  community.general.sorcery:
    grimoire: games
    repository: "rsync://download.sourcemage.org::codex/games"
    state: present

- name: Make sure a specific branch of stable grimoire is pulled from git
  community.general.sorcery:
    grimoire: stable.git
    repository: "git://download.sourcemage.org/smgl/grimoire.git:stable.git:stable-0.62"
    state: present

- name: Update only Sorcery itself
  community.general.sorcery:
    update: true

