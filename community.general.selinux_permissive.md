> MODULE [1mcommunity.general.selinux_permissive[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/selinux_permissive.py)

  Add and remove a domain from the list of permissive domains.

[1mOPTIONS[0m (red indicates it is required):

   [1mdomain[0m  The domain that will be added or removed from the list of
           permissive domains.
        aliases: [name]
        type: str

   no_reload  Disable reloading of the SELinux policy after making
              change to a domain's permissive setting.
              The default is `false', which causes policy to be
              reloaded when a domain changes state.
              Reloading the policy does not work on older versions of
              the `policycoreutils-python' library, for example in EL
              6.".
        default: false
        type: bool

   [1mpermissive[0m  Indicate if the domain should or should not be set as
               permissive.
        type: bool

   store   Name of the SELinux policy store to use.
        default: ''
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

[1mNOTES:[0m
      * Requires a recent version of SELinux and
        `policycoreutils-python' (EL 6 or newer).

[1mREQUIREMENTS:[0m  policycoreutils-python


[1mAUTHOR[0m: Michael Scherer (@mscherer) <misc@zarb.org>

[1mEXAMPLES:[0m
- name: Change the httpd_t domain to permissive
  community.general.selinux_permissive:
    name: httpd_t
    permissive: true

