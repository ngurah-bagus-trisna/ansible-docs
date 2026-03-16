> MODULE [1mcommunity.general.sefcontext[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sefcontext.py)

  Manages SELinux file context mapping definitions.
  Similar to the `semanage fcontext' command.

[1mOPTIONS[0m (red indicates it is required):

   ftype   The file type that should have SELinux contexts applied.
           The following file type options are available:
           `a' for all files,
           `b' for block devices,
           `c' for character devices,
           `d' for directories,
           `f' for regular files,
           `l' for symbolic links,
           `p' for named pipes,
           `s' for socket files.
        choices: [a, b, c, d, f, l, p, s]
        default: a
        type: str

   ignore_selinux_state  Useful for scenarios (chrooted environment)
                         that you cannot get the real SELinux state.
        default: false
        type: bool

   reload  Reload SELinux policy after commit.
           Note that this does not apply SELinux file contexts to
           existing files.
        default: true
        type: bool

   selevel  SELinux range for the specified `target'.
            Defaults to `s0' for new file contexts and to existing
            value when modifying file contexts.
        aliases: [serange]
        default: null
        type: str

   setype  SELinux type for the specified `target'.
        default: null
        type: str

   seuser  SELinux user for the specified `target'.
           Defaults to `system_u' for new file contexts and to
           existing value when modifying file contexts.
        default: null
        type: str

   state   Whether the SELinux file context must be `absent' or
           `present'.
           Specifying `absent' without either `setype' or `substitute'
           deletes both SELinux type or path substitution mappings
           that match `target'.
        choices: [absent, present]
        default: present
        type: str

   substitute  Path to use to substitute file context(s) for the
               specified `target'. The context labeling for the
               `target' subtree is made equivalent to this path.
               This is also referred to as SELinux file context
               equivalence and it implements the `equal' functionality
               of the SELinux management tools.
        aliases: [equal]
        default: null
        type: str

   [1mtarget[0m  Target path (expression).
        aliases: [path]
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against.
        platforms: linux
        support: N/A

[1mNOTES:[0m
      * The changes are persistent across reboots.
      * `setype' and `substitute' are mutually exclusive.
      * If `state=present' then one of `setype' or `substitute'
        is mandatory.
      * The community.general.sefcontext module does not modify
        existing files to the new SELinux context(s), so it is
        advisable to first create the SELinux file contexts
        before creating files, or run `restorecon' manually for
        the existing files that require the new SELinux file
        contexts.
      * Not applying SELinux fcontexts to existing files is a
        deliberate decision as it would be unclear what reported
        changes would entail to, and there is no guarantee that
        applying SELinux fcontext does not pick up other
        unrelated prior changes.

[1mREQUIREMENTS:[0m  libselinux-python, policycoreutils-python


[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Allow apache to modify files in /srv/git_repos
  community.general.sefcontext:
    target: '/srv/git_repos(/.*)?'
    setype: httpd_sys_rw_content_t
    state: present

- name: Substitute file contexts for path /srv/containers with /var/lib/containers
  community.general.sefcontext:
    target: /srv/containers
    substitute: /var/lib/containers
    state: present

- name: Delete file context path substitution for /srv/containers
  community.general.sefcontext:
    target: /srv/containers
    substitute: /var/lib/containers
    state: absent

- name: Delete any file context mappings for path /srv/git
  community.general.sefcontext:
    target: /srv/git
    state: absent

- name: Apply new SELinux file context to filesystem
  ansible.builtin.command: restorecon -irv /srv/git_repos

