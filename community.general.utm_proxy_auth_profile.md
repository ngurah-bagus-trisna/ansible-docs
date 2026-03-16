> MODULE [1mcommunity.general.utm_proxy_auth_profile[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/utm_proxy_auth_profile.py)

  Create, update or destroy a reverse_proxy auth_profile entry in
  SOPHOS UTM.
  This module needs to have the REST Ability of the UTM to be
  activated.

[1mOPTIONS[0m (red indicates it is required):

   [1maaa[0m     List of references to utm_aaa objects (allowed users or
           groups).
        elements: str
        type: list

   backend_mode  Specifies if the backend server needs authentication
                 ([Basic|None]).
        choices: [Basic, None]
        default: None
        type: str

   backend_strip_basic_auth  Should the login data be stripped when
                             proxying the request to the backend host.
        default: true
        type: bool

   backend_user_prefix  Prefix string to prepend to the username for
                        backend authentication.
        default: ''
        type: str

   backend_user_suffix  Suffix string to append to the username for
                        backend authentication.
        default: ''
        type: str

   [1mbasic_prompt[0m  The message in the basic authentication prompt.
        type: str

   comment  Optional comment string.
        default: ''
        type: str

   frontend_cookie  Frontend cookie name.
        default: null
        type: str

   frontend_cookie_secret  Frontend cookie secret.
        default: null
        type: str

   frontend_form  Frontend authentication form name.
        default: null
        type: str

   frontend_form_template  Frontend authentication form template.
        default: ''
        type: str

   frontend_login  Frontend login name.
        default: null
        type: str

   frontend_logout  Frontend logout name.
        default: null
        type: str

   frontend_mode  Frontend authentication mode (Form|Basic).
        choices: [Basic, Form]
        default: Basic
        type: str

   frontend_realm  Frontend authentication realm.
        default: null
        type: str

   frontend_session_allow_persistency  Allow session persistency.
        default: false
        type: bool

   [1mfrontend_session_lifetime[0m  Session lifetime.
        type: int

   frontend_session_lifetime_limited  Specifies if limitation of
                                      session lifetime is active.
        default: true
        type: bool

   frontend_session_lifetime_scope  Scope for
                                    frontend_session_lifetime
                                    (days|hours|minutes).
        choices: [days, hours, minutes]
        default: hours
        type: str

   [1mfrontend_session_timeout[0m  Session timeout.
        type: int

   frontend_session_timeout_enabled  Specifies if session timeout is
                                     active.
        default: true
        type: bool

   frontend_session_timeout_scope  Scope for frontend_session_timeout
                                   (days|hours|minutes).
        choices: [days, hours, minutes]
        default: minutes
        type: str

   headers  A dictionary of additional headers to be sent to POST and
            PUT requests.
            Is needed for some modules.
        default: {}
        type: dict

   logout_delegation_urls  List of logout URLs that logouts are
                           delegated to.
        default: []
        elements: str
        type: list

   logout_mode  Mode of logout (None|Delegation).
        choices: [None, Delegation]
        default: None
        type: str

   [1mname[0m    The name of the object. Will be used to identify the entry.
        type: str

   redirect_to_requested_url  Should a redirect to the requested URL
                              be made.
        default: false
        type: bool

   state   The desired state of the object.
           `present' will create or update an object.
           `absent' will delete an object if it was present.
        choices: [absent, present]
        default: present
        type: str

   [1mutm_host[0m  The REST Endpoint of the Sophos UTM.
        type: str

   utm_port  The port of the REST interface.
        default: 4444
        type: int

   utm_protocol  The protocol of the REST Endpoint.
        choices: [http, https]
        default: https
        type: str

   [1mutm_token[0m  The token used to identify at the REST-API.
              See
              https://www.sophos.com/en-us/medialibrary/PDFs/documentation/UTMonAWS/Sophos-UTM-RESTful-API.pdf?la=en,
              Chapter 2.4.2.
        type: str

   validate_certs  Whether the REST interface's SSL certificate should
                   be verified or not.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Stephan Schwarz (@stearz)

[1mEXAMPLES:[0m
- name: Create UTM proxy_auth_profile
  community.general.utm_proxy_auth_profile:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestAuthProfileEntry
    aaa: [REF_OBJECT_STRING, REF_ANOTHEROBJECT_STRING]
    basic_prompt: "Authentication required: Please login"
    frontend_session_lifetime: 1
    frontend_session_timeout: 1
    state: present

- name: Remove UTM proxy_auth_profile
  community.general.utm_proxy_auth_profile:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestAuthProfileEntry
    state: absent

- name: Read UTM proxy_auth_profile
  community.general.utm_proxy_auth_profile:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestAuthProfileEntry
    state: info

[1mRETURN VALUES:[0m

   result  The utm object that was created.
        returned: success
        type: complex
        contains:

           _locked  Whether or not the object is currently locked.
          type: bool

           _ref  The reference name of the object.
          type: str

           _type  The type of the object.
          type: str

           aaa  List of references to utm_aaa objects (allowed users
                or groups).
          type: list

           backend_mode  Specifies if the backend server needs
                         authentication ([Basic|None]).
          type: str

           backend_strip_basic_auth  Should the login data be stripped
                                     when proxying the request to the
                                     backend host.
          type: bool

           backend_user_prefix  Prefix string to prepend to the
                                username for backend authentication.
          type: str

           backend_user_suffix  Suffix string to append to the
                                username for backend authentication.
          type: str

           basic_prompt  The message in the basic authentication
                         prompt.
          type: str

           comment  Optional comment string.
          type: str

           frontend_cookie  Frontend cookie name.
          type: str

           frontend_form  Frontend authentication form name.
          type: str

           frontend_form_template  Frontend authentication form
                                   template.
          type: str

           frontend_login  Frontend login name.
          type: str

           frontend_logout  Frontend logout name.
          type: str

           frontend_mode  Frontend authentication mode (Form|Basic).
          type: str

           frontend_realm  Frontend authentication realm.
          type: str

           frontend_session_allow_persistency  Allow session
                                               persistency.
          type: bool

           frontend_session_lifetime  Session lifetime.
          type: int

           frontend_session_lifetime_limited  Specifies if limitation
                                              of session lifetime is
                                              active.
          type: bool

           frontend_session_lifetime_scope  Scope for
                                            frontend_session_lifetime
                                            (days|hours|minutes).
          type: str

           frontend_session_timeout  Session timeout.
          type: int

           frontend_session_timeout_enabled  Specifies if session
                                             timeout is active.
          type: bool

           frontend_session_timeout_scope  Scope for
                                           frontend_session_timeout
                                           (days|hours|minutes).
          type: str

           logout_delegation_urls  List of logout URLs that logouts
                                   are delegated to.
          type: list

           logout_mode  Mode of logout (None|Delegation).
          type: str

           name  The name of the object.
          type: str

           redirect_to_requested_url  Should a redirect to the
                                      requested URL be made.
          type: bool

