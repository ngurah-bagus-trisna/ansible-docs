> MODULE [1mcommunity.general.xml[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/xml.py)

  A CRUD-like interface to managing bits of XML files.

[1mOPTIONS[0m (red indicates it is required):

   add_children  Add additional child-element(s) to a selected element
                 for a given `xpath'.
                 Child elements must be given in a list and each item
                 may be either a string (for example
                 `children=ansible' to add an empty `<ansible/>' child
                 element), or a hash where the key is an element name
                 and the value is the element value.
                 This parameter requires `xpath' to be set.
        default: null
        elements: raw
        type: list

   attribute  The attribute to select when using parameter `value'.
              This is a string, not prepended with `@'.
        default: null
        type: raw

   backup  Create a backup file including the timestamp information so
           you can get the original file back if you somehow clobbered
           it incorrectly.
        default: false
        type: bool

   content  Search for a given `xpath' and get content.
            This parameter requires `xpath' to be set.
        choices: [attribute, text]
        default: null
        type: str

   count   Search for a given `xpath' and provide the count of any
           matches.
           This parameter requires `xpath' to be set.
        default: false
        type: bool

   input_type  Type of input for `add_children' and `set_children'.
        choices: [xml, yaml]
        default: yaml
        type: str

   insertafter  Add additional child-element(s) after the last
                selected element for a given `xpath'.
                Child elements must be given in a list and each item
                may be either a string (for example `children=ansible'
                to add an empty `<ansible/>' child element), or a hash
                where the key is an element name and the value is the
                element value.
                This parameter requires `xpath' to be set.
        default: false
        type: bool

   insertbefore  Add additional child-element(s) before the first
                 selected element for a given `xpath'.
                 Child elements must be given in a list and each item
                 may be either a string (for example
                 `children=ansible' to add an empty `<ansible/>' child
                 element), or a hash where the key is an element name
                 and the value is the element value.
                 This parameter requires `xpath' to be set.
        default: false
        type: bool

   namespaces  The namespace `prefix:uri' mapping for the XPath
               expression.
               Needs to be a `dict', not a `list' of items.
        default: {}
        type: dict

   path    Path to the file to operate on.
           This file must exist ahead of time.
           This parameter is required, unless `xmlstring' is given.
        aliases: [dest, file]
        default: null
        type: path

   pretty_print  Pretty print XML output.
        default: false
        type: bool

   print_match  Search for a given `xpath' and print out any matches.
                This parameter requires `xpath' to be set.
        default: false
        type: bool

   set_children  Set the child-element(s) of a selected element for a
                 given `xpath'.
                 Removes any existing children.
                 Child elements must be specified as in
                 `add_children'.
                 This parameter requires `xpath' to be set.
        default: null
        elements: raw
        type: list

   state   Set or remove an xpath selection (node(s), attribute(s)).
        aliases: [ensure]
        choices: [absent, present]
        default: present
        type: str

   strip_cdata_tags  Remove CDATA tags surrounding text values.
                     Note that this might break your XML file if text
                     values contain characters that could be
                     interpreted as XML.
        default: false
        type: bool

   value   Desired state of the selected attribute.
           Either a string, or to unset a value, the Python `None'
           keyword (YAML Equivalent, `null').
           Elements default to no value (but present).
           Attributes default to an empty string.
        default: null
        type: raw

   xmlstring  A string containing XML on which to operate.
              This parameter is required, unless `path' is given.
        default: null
        type: str

   xpath   A valid XPath expression describing the item(s) you want to
           manipulate.
           Operates on the document root, `/', by default.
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
        support: full

[1mNOTES:[0m
      * Use the `--check' and `--diff' options when testing your
        expressions.
      * The diff output is automatically pretty-printed, so may
        not reflect the actual file content, only the file
        structure.
      * This module does not handle complicated xpath
        expressions, so limit xpath selectors to simple
        expressions.
      * Beware that in case your XML elements are namespaced,
        you need to use the `namespaces' parameter, see the
        examples.
      * Namespaces prefix should be used for all children of an
        element where namespace is defined, unless another
        namespace is defined for them.

[1mSEE ALSO:[0m
      * XML module development community wiki (archived)
           More information related to the development of this
           xml module.
           https://github.com/ansible/community/wiki/Module:-xml
      * Introduction to XPath
           A brief tutorial on XPath (w3schools.com).
           https://www.w3schools.com/xml/xpath_intro.asp
      * XPath Reference document
           The reference documentation on XSLT/XPath
           (developer.mozilla.org).
           https://developer.mozilla.org/en-US/docs/Web/XPath

[1mREQUIREMENTS:[0m  lxml >= 2.3.0


[1mAUTHOR[0m: Tim Bielawa (@tbielawa), Magnus Hedemark (@magnus919), Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
# Consider the following XML file:
#
# <business type="bar">
#   <name>Tasty Beverage Co.</name>
#     <beers>
#       <beer>Rochefort 10</beer>
#       <beer>St. Bernardus Abbot 12</beer>
#       <beer>Schlitz</beer>
#    </beers>
#   <rating subjective="true">10</rating>
#   <website>
#     <mobilefriendly/>
#     <address>http://tastybeverageco.com</address>
#   </website>
# </business>

- name: Remove the 'subjective' attribute of the 'rating' element
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/rating/@subjective
    state: absent

- name: Set the rating to '11'
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/rating
    value: 11

# Retrieve and display the number of nodes
- name: Get count of 'beers' nodes
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/beers/beer
    count: true
  register: hits

- ansible.builtin.debug:
    var: hits.count

# Example where parent XML nodes are created automatically
- name: Add a 'phonenumber' element to the 'business' element
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/phonenumber
    value: 555-555-1234

- name: Add several more beers to the 'beers' element
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/beers
    add_children:
      - beer: Old Rasputin
      - beer: Old Motor Oil
      - beer: Old Curmudgeon

- name: Add several more beers to the 'beers' element and add them before the 'Rochefort 10' element
  community.general.xml:
    path: /foo/bar.xml
    xpath: '/business/beers/beer[text()="Rochefort 10"]'
    insertbefore: true
    add_children:
      - beer: Old Rasputin
      - beer: Old Motor Oil
      - beer: Old Curmudgeon

# NOTE: The 'state' defaults to 'present' and 'value' defaults to 'null' for elements
- name: Add a 'validxhtml' element to the 'website' element
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/website/validxhtml

- name: Add an empty 'validatedon' attribute to the 'validxhtml' element
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/website/validxhtml/@validatedon

- name: Add or modify an attribute, add element if needed
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/website/validxhtml
    attribute: validatedon
    value: 1976-08-05

# How to read an attribute value and access it in Ansible
- name: Read an element's attribute values
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/website/validxhtml
    content: attribute
  register: xmlresp

- name: Show an attribute value
  ansible.builtin.debug:
    var: xmlresp.matches[0].validxhtml.validatedon

- name: Remove all children from the 'website' element (option 1)
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/website/*
    state: absent

- name: Remove all children from the 'website' element (option 2)
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business/website
    set_children: []

# In case of namespaces, like in below XML, they have to be explicitly stated.
#
# <foo xmlns="http://x.test" xmlns:attr="http://z.test">
#   <bar>
#     <baz xmlns="http://y.test" attr:my_namespaced_attribute="true" />
#   </bar>
# </foo>

# NOTE: There is the prefix 'x' in front of the 'bar' element, too.
- name: Set namespaced '/x:foo/x:bar/y:baz/@z:my_namespaced_attribute' to 'false'
  community.general.xml:
    path: foo.xml
    xpath: /x:foo/x:bar/y:baz
    namespaces:
      x: http://x.test
      y: http://y.test
      z: http://z.test
    attribute: z:my_namespaced_attribute
    value: 'false'

- name: Adding building nodes with floor subnodes from a YAML variable
  community.general.xml:
    path: /foo/bar.xml
    xpath: /business
    add_children:
      - building:
# Attributes
          name: Scumm bar
          location: Monkey island
# Subnodes
          _:
            - floor: Pirate hall
            - floor: Grog storage
            - construction_date: "1990" # Only strings are valid
      - building: Grog factory

# Consider this XML for following example -
#
# <config>
#   <element name="test1">
#     <text>part to remove</text>
#   </element>
#   <element name="test2">
#     <text>part to keep</text>
#   </element>
# </config>

- name: Delete element node based upon attribute
  community.general.xml:
    path: bar.xml
    xpath: /config/element[@name='test1']
    state: absent

[1mRETURN VALUES:[0m

   actions  A dictionary with the original xpath, namespaces and
            state.
        returned: success
        sample:
          namespaces:
          - namespace1
          - namespace2
          state: present
          xpath: xpath
        type: dict

   backup_file  The name of the backup file that was created.
        returned: when `backup=true'
        sample: /path/to/file.xml.1942.2017-08-24@14:16:01~
        type: str

   count   The count of xpath matches.
        returned: when parameter `count' is set
        sample: 2
        type: int

   matches  The xpath matches found.
        returned: when parameter `print_match' is set
        type: list

   msg     A message related to the performed action(s).
        returned: always
        type: str

   xmlstring  An XML string of the resulting output.
        returned: when parameter `xmlstring' is set
        type: str

