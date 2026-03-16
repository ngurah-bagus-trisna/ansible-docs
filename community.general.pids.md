> MODULE [1mcommunity.general.pids[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pids.py)

  Retrieves a list of PIDs of given process name in Ansible
  controller/controlled machines. Returns an empty list if no process
  in that name exists.

[1mOPTIONS[0m (red indicates it is required):

   ignore_case  Ignore case in pattern if using the `pattern' option.
        default: false
        type: bool

   name    The name of the process(es) you want to get PID(s) for.
        default: null
        type: str

   pattern  The pattern (regular expression) to match the process(es)
            you want to get PID(s) for.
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

[1mREQUIREMENTS:[0m  psutil(python module)


[1mAUTHOR[0m: Saranya Sridharan (@saranyasridharan)

[1mEXAMPLES:[0m
# Pass the process name
- name: Getting process IDs of the process
  community.general.pids:
    name: python
  register: pids_of_python

- name: Printing the process IDs obtained
  ansible.builtin.debug:
    msg: "PIDS of python:{{pids_of_python.pids|join(',')}}"

- name: Getting process IDs of processes matching pattern
  community.general.pids:
    pattern: python(2(\.7)?|3(\.6)?)?\s+myapp\.py
  register: myapp_pids

[1mRETURN VALUES:[0m

   pids    Process IDs of the given process.
        returned: list of none, one, or more process IDs
        sample: [100, 200]
        type: list

