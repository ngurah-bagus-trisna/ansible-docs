> MODULE [1mcommunity.general.pear[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pear.py)

  Manage PHP packages with the pear package manager.

[1mOPTIONS[0m (red indicates it is required):

   executable  Path to the pear executable.
        default: null
        type: path

   [1mname[0m    Name of the package to install, upgrade, or remove.
        aliases: [pkg]
        type: str

   prompts  List of regular expressions that can be used to detect
            prompts during pear package installation to answer the
            expected question.
            Prompts will be processed in the same order as the
            packages list.
            You can optionally specify an answer to any question in
            the list.
            If no answer is provided, the list item will only contain
            the regular expression.
            To specify an answer, the item will be a dict with the
            regular expression as key and the answer as value
            `my_regular_expression: 'an_answer''.
            You can provide a list containing items with or without
            answer.
            A prompt list can be shorter or longer than the packages
            list but will issue a warning.
            If you want to specify that a package will not need
            prompts in the middle of a list, `null'.
        default: null
        elements: raw
        type: list

   state   Desired state of the package.
        choices: [present, installed, latest, absent, removed]
        default: present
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

[1mAUTHOR[0m: Jonathan Lestrelin (@jle64) <jonathan.lestrelin@gmail.com>

[1mEXAMPLES:[0m
- name: Install pear package
  community.general.pear:
    name: Net_URL2
    state: present

- name: Install pecl package
  community.general.pear:
    name: pecl/json_post
    state: present

- name: Install pecl package with expected prompt
  community.general.pear:
    name: pecl/apcu
    state: present
    prompts:
      - (.*)Enable internal debugging in APCu \[no\]

- name: Install pecl package with expected prompt and an answer
  community.general.pear:
    name: pecl/apcu
    state: present
    prompts:
      - (.*)Enable internal debugging in APCu \[no\]: "yes"

- name: Install multiple pear/pecl packages at once with prompts. Prompts will be processed on the same order as the packages
    order. If there is more prompts than packages, packages without prompts will be installed without any prompt expected.
    If there is more packages than prompts, additional prompts will be ignored.
  community.general.pear:
    name: pecl/gnupg, pecl/apcu
    state: present
    prompts:
      - I am a test prompt because gnupg doesnt asks anything
      - (.*)Enable internal debugging in APCu \[no\]: "yes"

- name: Install multiple pear/pecl packages at once skipping the first prompt. Prompts will be processed on the same order
    as the packages order. If there is more prompts than packages, packages without prompts will be installed without any
    prompt expected. If there is more packages than prompts, additional prompts will be ignored.
  community.general.pear:
    name: pecl/gnupg, pecl/apcu
    state: present
    prompts:
      - null
      - (.*)Enable internal debugging in APCu \[no\]: "yes"

- name: Upgrade package
  community.general.pear:
    name: Net_URL2
    state: latest

- name: Remove packages
  community.general.pear:
    name: Net_URL2,pecl/json_post
    state: absent

