> MODULE [1mansible.posix.at[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/at.py)

  Use this module to schedule a command or script file to run once in
  the future.
  All jobs are executed in the 'a' queue.

[1mOPTIONS[0m (red indicates it is required):

   command  A command to be executed in the future.
        default: null
        type: str

   count   The count of units in the future to execute the command or
           script file.
        default: null
        type: int

   script_file  An existing script file to be executed in the future.
        default: null
        type: str

   state   The state dictates if the command or script file should be
           evaluated as present(added) or absent(deleted).
        choices: [absent, present]
        default: present
        type: str

   unique  If a matching job is present a new job will not be added.
        default: false
        type: bool

   units   The type of units in the future to execute the command or
           script file.
        choices: [minutes, hours, days, weeks]
        default: null
        type: str

[1mREQUIREMENTS:[0m  at


[1mAUTHOR[0m: Richard Isaacson (@risaacson)

[1mEXAMPLES:[0m
- name: Schedule a command to execute in 20 minutes as root
  ansible.posix.at:
    command: ls -d / >/dev/null
    count: 20
    units: minutes

- name: Match a command to an existing job and delete the job
  ansible.posix.at:
    command: ls -d / >/dev/null
    state: absent

- name: Schedule a command to execute in 20 minutes making sure it is unique in the queue
  ansible.posix.at:
    command: ls -d / >/dev/null
    count: 20
    units: minutes
    unique: true

