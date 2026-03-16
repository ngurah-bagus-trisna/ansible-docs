> MODULE [1mansible.builtin.pause[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/pause.py)

  Pauses playbook execution for a set amount of time, or until a
  prompt is acknowledged. All parameters are optional. The default
  behavior is to pause with a prompt.
  To pause/wait/sleep per host, use the ansible.builtin.wait_for
  module.
  You can use `ctrl+c' if you wish to advance a pause earlier than it
  is set to expire or if you need to abort a playbook run entirely. To
  continue early press `ctrl+c' and then `c'. To abort a playbook
  press `ctrl+c' and then `a'.
  Prompting for a set amount of time is not supported. Pausing
  playbook execution is interruptible but does not return user input.
  The pause module integrates into async/parallelized playbooks
  without any special considerations (see Rolling Updates). When using
  pauses with the `serial' playbook parameter (as in rolling updates)
  you are only prompted once for the current group of hosts.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   echo    Controls whether or not keyboard input is shown when
           typing.
           Only has effect if neither `seconds' nor `minutes' are set.
        default: 'yes'
        type: bool

   minutes  A positive number of minutes to pause for.
        default: null

   prompt  Optional text to use for the prompt message.
           User input is only returned if `seconds' and `minutes' are
           both not specified, otherwise this is just a custom message
           before playbook execution is paused.
        default: null

   seconds  A positive number of seconds to pause for.
        default: null

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: none

        [4mbecome:[0m
        description: Is usable alongside become keywords
        support: none

        [4mbypass_host_loop:[0m
        description:
        - Forces a 'global' task that does not execute per host, this bypasses per host templating
          and serial, throttle and other loop considerations
        - Conditionals will work as if `run_once' is being used, variables used will be from
          the first available host
        - This action will not work normally outside of lockstep strategies
        support: full

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mconnection:[0m
        description: Uses the target's configured connection information to execute code on
          it
        support: none

        [4mdelegation:[0m
        description: Can be used in conjunction with delegate_to and related keywords
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: all
        support: N/A

[1mNOTES:[0m
      * Starting in 2.2, if you specify 0 or negative for
        minutes or seconds, it will wait for 1 second,
        previously it would wait indefinitely.
      * User input is not captured or echoed, regardless of echo
        setting, when minutes or seconds is specified.

[1mAUTHOR[0m: Tim Bielawa (@tbielawa)

[1mEXAMPLES:[0m
- name: Pause for 5 minutes to build app cache
  ansible.builtin.pause:
    minutes: 5

- name: Pause until you can verify updates to an application were successful
  ansible.builtin.pause:

- name: A helpful reminder of what to look out for post-update
  ansible.builtin.pause:
    prompt: "Make sure org.foo.FooOverload exception is not present"

- name: Pause to get some sensitive input
  ansible.builtin.pause:
    prompt: "Enter a secret"
    echo: no

[1mRETURN VALUES:[0m

   delta   Time paused in seconds
        returned: always
        sample: 2
        type: str

   echo    Value of echo setting
        returned: always
        sample: true
        type: bool

   start   Time when started pausing
        returned: always
        sample: '2017-02-23 14:35:07.298862'
        type: str

   stdout  Output of pause module
        returned: always
        sample: Paused for 0.04 minutes
        type: str

   stop    Time when ended pausing
        returned: always
        sample: '2017-02-23 14:35:09.552594'
        type: str

   user_input  User input from interactive console
        returned: if no waiting time set
        sample: Example user input
        type: str

