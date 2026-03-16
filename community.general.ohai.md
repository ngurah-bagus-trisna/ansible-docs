> MODULE [1mcommunity.general.ohai[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ohai.py)

  Similar to the community.general.facter module, this runs the
  [4mOhai[0m discovery program (https://docs.chef.io/ohai.html) on
  the remote host and returns JSON inventory data. [4mOhai[0m data
  is a bit more verbose and nested than [4mfacter[0m.

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  ohai


[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan (@mpdehaan)

[1mEXAMPLES:[0m
ansible webservers -m ohai --tree=/tmp/ohaidata
...

