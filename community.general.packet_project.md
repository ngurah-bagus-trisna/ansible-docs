> MODULE [1mcommunity.general.packet_project[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/packet_project.py)

  Create/delete a project in Packet host.
  API is documented at
  https://www.packet.com/developers/api/#projects.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Packet API token. You can also supply it in environment
               variable `PACKET_API_TOKEN'.
        default: null
        type: str

   custom_data  Custom data about the project to create.
        default: null
        type: str

   id      UUID of the project which you want to remove.
        default: null
        type: str

   name    Name for/of the project.
        default: null
        type: str

   org_id  UUID of the organization to create a project for.
           When blank, the API assumes the default organization.
        default: null
        type: str

   payment_method  Payment method is name of one of the payment
                   methods available to your user.
                   When blank, the API assumes the default payment
                   method.
        default: null
        type: str

   state   Indicate desired state of the target.
        choices: [present, absent]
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

[1mREQUIREMENTS:[0m  packet-python >= 1.40


[1mAUTHOR[0m: Tomas Karasek (@t0mk) <tom.to.the.k@gmail.com>, Nurfet Becirevic (@nurfet-becirevic) <nurfet.becirevic@gmail.com>

[1mEXAMPLES:[0m
# All the examples assume that you have your Packet API token in env var PACKET_API_TOKEN.
# You can also pass the api token in module param auth_token.

- name: Create new project
  hosts: localhost
  tasks:
    community.general.packet_project:
      name: "new project"

- name: Create new project within non-default organization
  hosts: localhost
  tasks:
    community.general.packet_project:
      name: "my org project"
      org_id: a4cc87f9-e00f-48c2-9460-74aa60beb6b0

- name: Remove project by id
  hosts: localhost
  tasks:
    community.general.packet_project:
      state: absent
      id: eef49903-7a09-4ca1-af67-4087c29ab5b6

- name: Create new project with non-default billing method
  hosts: localhost
  tasks:
    community.general.packet_project:
      name: "newer project"
      payment_method: "the other visa"

[1mRETURN VALUES:[0m

   changed  True if a project was created or removed.
        returned: success
        sample: true
        type: bool

   id      UUID of addressed project.
        returned: success
        type: str

   name    Name of addressed project.
        returned: success
        type: str

