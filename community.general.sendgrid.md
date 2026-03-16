> MODULE [1mcommunity.general.sendgrid[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sendgrid.py)

  Sends an email with a SendGrid account through their API, not
  through the SMTP service.

[1mOPTIONS[0m (red indicates it is required):

   api_key  Sendgrid API key to use instead of username/password.
        default: null
        type: str

   attachments  A list of relative or explicit paths of files you want
                to attach (7MB limit as per SendGrid docs).
        default: null
        elements: path
        type: list

   bcc     A list of email addresses to bcc.
        default: null
        elements: str
        type: list

   [1mbody[0m    The e-mail body content.
        type: str

   cc      A list of email addresses to cc.
        default: null
        elements: str
        type: list

   [1mfrom_address[0m  The address in the "from" field for the email.
        type: str

   from_name  The name you want to appear in the from field, for
              example `John Doe'.
        default: null
        type: str

   headers  A dict to pass on as headers.
        default: null
        type: dict

   html_body  Whether the body is html content that should be
              rendered.
        default: false
        type: bool

   password  Password that corresponds to the username.
             It is only required if `api_key' is not supplied.
        default: null
        type: str

   [1msubject[0m  The desired subject for the email.
        type: str

   [1mto_addresses[0m  A list with one or more recipient email addresses.
        elements: str
        type: list

   username  Username for logging into the SendGrid account.
             It is only required if `api_key' is not supplied.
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

[1mNOTES:[0m
      * This module is non-idempotent because it sends an email
        through the external API. It is idempotent only in the
        case that the module fails.
      * Like the other notification modules, this one requires
        an external dependency to work. In this case, you will
        need an active SendGrid account.
      * In order to use `api_key', `cc', `bcc', `attachments',
        `from_name', `html_body', and `headers' you must `pip
        install sendgrid'.

[1mREQUIREMENTS:[0m  sendgrid Python library 1.6.22 or lower (Sendgrid
        API V2 supported)


[1mAUTHOR[0m: Matt Makai (@makaimc)

[1mEXAMPLES:[0m
- name: Send an email to a single recipient that the deployment was successful
  community.general.sendgrid:
    username: "{{ sendgrid_username }}"
    password: "{{ sendgrid_password }}"
    from_address: "ansible@mycompany.com"
    to_addresses:
      - "ops@mycompany.com"
    subject: "Deployment success."
    body: "The most recent Ansible deployment was successful."
  delegate_to: localhost

- name: Send an email to more than one recipient that the build failed
  community.general.sendgrid:
    username: "{{ sendgrid_username }}"
    password: "{{ sendgrid_password }}"
    from_address: "build@mycompany.com"
    to_addresses:
      - "ops@mycompany.com"
      - "devteam@mycompany.com"
    subject: "Build failure!."
    body: "Unable to pull source repository from Git server."
  delegate_to: localhost

