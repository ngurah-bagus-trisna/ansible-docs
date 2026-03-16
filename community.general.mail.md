> MODULE [1mcommunity.general.mail[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/mail.py)

  This module is useful for sending emails from playbooks.
  One may wonder why automate sending emails? In complex environments
  there are from time to time processes that cannot be automated,
  either because you lack the authority to make it so, or because not
  everyone agrees to a common approach.
  If you cannot automate a specific step, but the step is
  non-blocking, sending out an email to the responsible party to make
  them perform their part of the bargain is an elegant way to put the
  responsibility in someone else's lap.
  Of course sending out a mail can be equally useful as a way to
  notify one or more people in a team that a specific action has been
  (successfully) taken.

[1mOPTIONS[0m (red indicates it is required):

   attach  A list of pathnames of files to attach to the message.
           Attached files will have their content-type set to
           `application/octet-stream'.
        default: []
        elements: path
        type: list

   bcc     The email-address(es) the mail is being 'blind' copied to.
           This is a list, which may contain address and phrase
           portions.
        default: []
        elements: str
        type: list

   body    The body of the email being sent.
        default: null
        type: str

   cc      The email-address(es) the mail is being copied to.
           This is a list, which may contain address and phrase
           portions.
        default: []
        elements: str
        type: list

   charset  The character set of email being sent.
        default: utf-8
        type: str

   ehlohost  Allows for manual specification of host for EHLO.
        default: null
        type: str

   headers  A list of headers which should be added to the message.
            Each individual header is specified as `header=value' (see
            example below).
        default: []
        elements: str
        type: list

   host    The mail server.
        default: localhost
        type: str

   message_id_domain  The domain name to use for the Message-ID header
                      <https://en.wikipedia.org/wiki/Message-ID>.
                      Note that this is only available on Python 3+.
                      On Python 2, this value will be ignored.
        default: ansible
        type: str

   password  If SMTP requires password.
        default: null
        type: str

   port    The mail server port.
           This must be a valid integer between `1' and `65534'.
        default: 25
        type: int

   secure  If `always', the connection will only send email if the
           connection is Encrypted. If the server does not accept the
           encrypted connection it will fail.
           If `try', the connection will attempt to setup a secure
           SSL/TLS session, before trying to send.
           If `never', the connection will not attempt to setup a
           secure SSL/TLS session, before sending.
           If `starttls', the connection will try to upgrade to a
           secure SSL/TLS connection, before sending. If it is unable
           to do so it will fail.
        choices: [always, never, starttls, try]
        default: try
        type: str

   sender  The email-address the mail is sent from. May contain
           address and phrase.
        aliases: [from]
        default: root
        type: str

   [1msubject[0m  The subject of the email being sent.
        aliases: [msg]
        type: str

   subtype  The minor mime type, can be either `plain' or `html'.
            The major type is always `text'.
        choices: [html, plain]
        default: plain
        type: str

   timeout  Sets the timeout in seconds for connection attempts.
        default: 20
        type: int

   to      The email-address(es) the mail is being sent to.
           This is a list, which may contain address and phrase
           portions.
        aliases: [recipients]
        default: root
        elements: str
        type: list

   username  If SMTP requires username.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Example playbook sending mail to root
  community.general.mail:
    subject: System {{ ansible_hostname }} has been successfully provisioned.
  delegate_to: localhost

- name: Sending an e-mail using Gmail SMTP servers
  community.general.mail:
    host: smtp.gmail.com
    port: 587
    username: username@gmail.com
    password: mysecret
    to: John Smith <john.smith@example.com>
    subject: Ansible-report
    body: System {{ ansible_hostname }} has been successfully provisioned.
  delegate_to: localhost

- name: Send e-mail to a bunch of users, attaching files
  community.general.mail:
    host: 127.0.0.1
    port: 2025
    subject: Ansible-report
    body: Hello, this is an e-mail. I hope you like it ;-)
    from: jane@example.net (Jane Jolie)
    to:
      - John Doe <j.d@example.org>
      - Suzie Something <sue@example.com>
    cc: Charlie Root <root@localhost>
    attach:
      - /etc/group
      - /tmp/avatar2.png
    headers:
      - Reply-To=john@example.com
      - X-Special="Something or other"
    charset: us-ascii
  delegate_to: localhost

- name: Sending an e-mail using the remote machine, not the Ansible controller node
  community.general.mail:
    host: localhost
    port: 25
    to: John Smith <john.smith@example.com>
    subject: Ansible-report
    body: System {{ ansible_hostname }} has been successfully provisioned.

- name: Sending an e-mail using Legacy SSL to the remote machine
  community.general.mail:
    host: localhost
    port: 25
    to: John Smith <john.smith@example.com>
    subject: Ansible-report
    body: System {{ ansible_hostname }} has been successfully provisioned.
    secure: always

- name: Sending an e-mail using StartTLS to the remote machine
  community.general.mail:
    host: localhost
    port: 25
    to: John Smith <john.smith@example.com>
    subject: Ansible-report
    body: System {{ ansible_hostname }} has been successfully provisioned.
    secure: starttls

- name: Sending an e-mail using StartTLS, remote server, custom EHLO, and timeout of 10 seconds
  community.general.mail:
    host: some.smtp.host.tld
    port: 25
    timeout: 10
    ehlohost: my-resolvable-hostname.tld
    to: John Smith <john.smith@example.com>
    subject: Ansible-report
    body: System {{ ansible_hostname }} has been successfully provisioned.
    secure: starttls

