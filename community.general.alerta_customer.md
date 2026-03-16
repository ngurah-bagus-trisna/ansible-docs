> MODULE [1mcommunity.general.alerta_customer[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/alerta_customer.py)

  Create or delete customers in Alerta with the REST API.

[1mOPTIONS[0m (red indicates it is required):

   [1malerta_url[0m  The Alerta API endpoint.
        type: str

   api_key  The access token for the API.
        default: null
        type: str

   api_password  The password for the API using basic auth.
        default: null
        type: str

   api_username  The username for the API using basic auth.
        default: null
        type: str

   [1mcustomer[0m  Name of the customer.
        type: str

   [1mmatch[0m   The matching logged in user for the customer.
        type: str

   state   Whether the customer should exist or not.
           Both `customer' and `match' identify a customer that should
           be added or removed.
        choices: [absent, present]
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

[1mSEE ALSO:[0m
      * API documentation
           Documentation for Alerta API.
           https://docs.alerta.io/api/reference.html#customers

[1mAUTHOR[0m: Christian Wollinger (@cwollinger)

[1mEXAMPLES:[0m
- name: Create customer
  community.general.alerta_customer:
    alerta_url: https://alerta.example.com
    api_username: admin@example.com
    api_password: password
    customer: Developer
    match: dev@example.com

- name: Delete customer
  community.general.alerta_customer:
    alerta_url: https://alerta.example.com
    api_username: admin@example.com
    api_password: password
    customer: Developer
    match: dev@example.com
    state: absent

[1mRETURN VALUES:[0m

   msg     Success or failure message.
        returned: always
        sample: Customer customer1 created
        type: str

   response  The response from the API.
        returned: always
        type: dict

