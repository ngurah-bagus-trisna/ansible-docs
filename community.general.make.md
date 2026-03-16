> MODULE [1mcommunity.general.make[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/make.py)

  Run targets in a Makefile.

[1mOPTIONS[0m (red indicates it is required):

   [1mchdir[0m   Change to this directory before running make.
        type: path

   file    Use a custom Makefile.
        default: null
        type: path

   jobs    Set the number of make jobs to run concurrently.
           Typically if set, this would be the number of processors
           and/or threads available to the machine.
           This is not supported by all make implementations.
        default: null
        type: int

   make    Use a specific make binary.
        default: null
        type: path

   params  Any extra parameters to pass to make.
           If the value is empty, only the key will be used. For
           example, `FOO:' will produce `FOO', not `FOO='.
        default: null
        type: dict

   target  The target to run.
           Typically this would be something like `install', `test',
           or `all'.
           `target' and `targets' are mutually exclusive.
        default: null
        type: str

   targets  The list of targets to run.
            Typically this would be something like `install', `test',
            or `all'.
            `target' and `targets' are mutually exclusive.
        default: null
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  make


[1mAUTHOR[0m: Linus Unnebäck (@LinusU) <linus@folkdatorn.se>

[1mEXAMPLES:[0m
- name: Build the default target
  community.general.make:
    chdir: /home/ubuntu/cool-project

- name: Run 'install' target as root
  community.general.make:
    chdir: /home/ubuntu/cool-project
    target: install
  become: true

- name: Build 'all' target with extra arguments
  community.general.make:
    chdir: /home/ubuntu/cool-project
    target: all
    params:
      NUM_THREADS: 4
      BACKEND: lapack

- name: Build 'all' target with a custom Makefile
  community.general.make:
    chdir: /home/ubuntu/cool-project
    target: all
    file: /some-project/Makefile

- name: build arm64 kernel on FreeBSD, with 16 parallel jobs
  community.general.make:
    chdir: /usr/src
    jobs: 16
    target: buildkernel
    params:
      # This adds -DWITH_FDT to the command line:
      -DWITH_FDT:
      # The following adds TARGET=arm64 TARGET_ARCH=aarch64 to the command line:
      TARGET: arm64
      TARGET_ARCH: aarch64

[1mRETURN VALUES:[0m

   chdir   The value of the module parameter `chdir'.
        returned: success
        type: str

   command  The command built and executed by the module.
        returned: success
        type: str

   file    The value of the module parameter `file'.
        returned: success
        type: str

   jobs    The value of the module parameter `jobs'.
        returned: success
        type: int

   params  The value of the module parameter `params'.
        returned: success
        type: dict

   target  The value of the module parameter `target'.
        returned: success
        type: str

   targets  The value of the module parameter `targets'.
        returned: success
        type: str

