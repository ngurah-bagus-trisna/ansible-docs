> MODULE [1mcommunity.general.pkg5_publisher[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pkg5_publisher.py)

  IPS packages are the native packages in Solaris 11 and higher.
  This modules will configure which publishers a client will download
  IPS packages from.

[1mOPTIONS[0m (red indicates it is required):

   enabled  Is the repository enabled or disabled?
        default: null
        type: bool

   mirror  A path or URL to the repository mirror.
           Multiple values may be provided.
        default: null
        elements: str
        type: list

   [1mname[0m    The publisher's name.
        aliases: [publisher]
        type: str

   origin  A path or URL to the repository.
           Multiple values may be provided.
        default: null
        elements: str
        type: list

   state   Whether to ensure that a publisher is present or absent.
        choices: [present, absent]
        default: present
        type: str

   sticky  Packages installed from a sticky repository can only
           receive updates from that repository.
        default: null
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Peter Oliver (@mavit)

[1mEXAMPLES:[0m
- name: Fetch packages for the solaris publisher direct from Oracle
  community.general.pkg5_publisher:
    name: solaris
    sticky: true
    origin: https://pkg.oracle.com/solaris/support/

- name: Configure a publisher for locally-produced packages
  community.general.pkg5_publisher:
    name: site
    origin: 'https://pkg.example.com/site/'

