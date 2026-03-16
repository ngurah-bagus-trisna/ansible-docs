> MODULE [1mansible.posix.rhel_facts[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/rhel_facts.py)

  Compatibility layer for using the "package" module for rpm-ostree
  based systems via setting the "pkg_mgr" fact correctly.

[1mSEE ALSO:[0m
      * Module ansible.builtin.package
           The official documentation on the
           ansible.builtin.package module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/package_module.html

[1mREQUIREMENTS:[0m  rpm-ostree


[1mAUTHOR[0m: Adam Miller (@maxamillion)

[1mEXAMPLES:[0m
- name: Playbook to use the package module on all RHEL footprints
  vars:
    ansible_facts_modules:
      - setup # REQUIRED to be run before all custom fact modules
      - ansible.posix.rhel_facts
  tasks:
    - name: Ensure packages are installed
      ansible.builtin.package:
        name:
          - htop
          - ansible
        state: present

[1mRETURN VALUES:[0m

   ansible_facts  Relevant Ansible Facts
        returned: when needed
        type: complex
        contains:

           pkg_mgr  System-level package manager override
          returned: when needed
          sample:
            pkg_mgr: ansible.posix.rhel_facts
          type: str

