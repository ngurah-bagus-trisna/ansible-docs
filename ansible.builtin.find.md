> MODULE [1mansible.builtin.find[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/find.py)

  Return a list of files based on specific criteria. Multiple criteria
  are AND'd together.
  For Windows targets, use the ansible.windows.win_find module
  instead.
  This module does not use the `find' command, it is a much simpler
  and slower Python implementation. It is intended for small and
  simple uses. Those that need the extra power or speed and have
  expertise with the UNIX command, should use it directly.

[1mOPTIONS[0m (red indicates it is required):

   age     Select files whose age is equal to or greater than the
           specified time.
           Use a negative age to find files equal to or less than the
           specified time.
           You can choose seconds, minutes, hours, days, or weeks by
           specifying the first letter of any of those words (e.g.,
           "1w").
        default: null
        type: str

   age_stamp  Choose the file property against which we compare age.
        choices: [atime, ctime, mtime]
        default: mtime
        type: str

   checksum_algorithm  Algorithm to determine checksum of file.
                       Will throw an error if the host is unable to
                       use specified algorithm.
                       The remote host has to support the hashing
                       method specified, `md5' can be unavailable if
                       the host is FIPS-140 compliant.
                       Availability might be restricted by the target
                       system, for example FIPS systems won't allow
                       md5 use
        aliases: [checksum, checksum_algo]
        choices: [md5, sha1, sha224, sha256, sha384, sha512]
        default: sha1
        type: str

   contains  A regular expression or pattern which should be matched
             against the file content.
             If `read_whole_file=false' it matches against the
             beginning of the line (uses `re.match()'). If
             `read_whole_file=true', it searches anywhere for that
             pattern (uses `re.search()').
             Works only when `file_type' is `file'.
        default: null
        type: str

   depth   Set the maximum number of levels to descend into.
           Setting `recurse=false' will override this value, which is
           effectively depth 1.
           Default is unlimited depth.
        default: null
        type: int

   encoding  When doing a `contains' search, determine the encoding of
             the files to be searched.
        default: null
        type: str

   exact_mode  Restrict mode matching to exact matches only, and not
               as a minimum set of permissions to match.
        default: true
        type: bool

   excludes  One or more (shell or regex) patterns, which type is
             controlled by `use_regex' option.
             Items whose basenames match an `excludes' pattern are
             culled from `patterns' matches. Multiple patterns can be
             specified using a list.
        aliases: [exclude]
        default: null
        elements: str
        type: list

   file_type  Type of file to select.
              The `link' and `any' choices were added in Ansible 2.3.
        choices: [any, directory, file, link]
        default: file
        type: str

   follow  Set this to `true' to follow symlinks in path for systems
           with python 2.6+.
        default: false
        type: bool

   get_checksum  Whether to return a checksum of the file.
        default: false
        type: bool

   hidden  Set this to `true' to include hidden files, otherwise they
           will be ignored.
        default: false
        type: bool

   limit   Limit the maximum number of matching paths returned. After
           finding this many, the find action will stop looking.
           Matches are made from the top, down (i.e. shallowest
           directory first).
           If not set, or set to v(null), it will do unlimited
           matches.
           Default is unlimited matches.
        default: null
        type: int

   mode    Choose objects matching a specified permission. This value
           is restricted to modes that can be applied using the python
           `os.chmod' function.
           The mode can be provided as an octal such as `"0644"' or as
           symbolic such as `u=rw,g=r,o=r'.
        default: null
        type: raw

   [1mpaths[0m   List of paths of directories to search. All paths must be
           fully qualified.
           From ansible-core 2.18 and onwards, the data type has
           changed from `str' to `path'.
        aliases: [name, path]
        elements: path
        type: list

   patterns  One or more (shell or regex) patterns, which type is
             controlled by `use_regex' option.
             The patterns restrict the list of files to be returned to
             those whose basenames match at least one of the patterns
             specified. Multiple patterns can be specified using a
             list.
             The pattern is matched against the file base name,
             excluding the directory.
             When using regexen, the pattern MUST match the ENTIRE
             file name, not just parts of it. So if you are looking to
             match all files ending in .default, you'd need to use
             `.*\.default' as a regexp and not just `\.default'.
             This parameter expects a list, which can be either comma
             separated or YAML. If any of the patterns contain a
             comma, make sure to put them in a list to avoid splitting
             the patterns in undesirable ways.
             Defaults to `*' when `use_regex=False', or `.*' when
             `use_regex=True'.
        aliases: [pattern]
        default: []
        elements: str
        type: list

   read_whole_file  When doing a `contains' search, determines whether
                    the whole file should be read into memory or if
                    the regex should be applied to the file
                    line-by-line.
                    Setting this to `true' can have performance and
                    memory implications for large files.
                    This uses `re.search()' instead of `re.match()'.
        default: false
        type: bool

   recurse  If target is a directory, recursively descend into the
            directory looking for files.
        default: false
        type: bool

   size    Select files whose size is equal to or greater than the
           specified size.
           Use a negative size to find files equal to or less than the
           specified size.
           Unqualified values are in bytes but b, k, m, g, and t can
           be appended to specify bytes, kilobytes, megabytes,
           gigabytes, and terabytes, respectively.
           Size is not evaluated for directories.
        default: null
        type: str

   use_regex  If `false', the patterns are file globs (shell).
              If `true', they are python regexes.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        details: since this action does not modify the target it just executes normally during
          check mode
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mSEE ALSO:[0m
      * Module ansible.windows.win_find

[1mAUTHOR[0m: Brian Coca (@bcoca)

[1mEXAMPLES:[0m
- name: Recursively find /tmp files older than 2 days
  ansible.builtin.find:
    paths: /tmp
    age: 2d
    recurse: yes

- name: Recursively find /tmp files older than 4 weeks and equal or greater than 1 megabyte
  ansible.builtin.find:
    paths: /tmp
    age: 4w
    size: 1m
    recurse: yes

- name: Recursively find /var/tmp files with last access time greater than 3600 seconds
  ansible.builtin.find:
    paths: /var/tmp
    age: 3600
    age_stamp: atime
    recurse: yes

- name: Find /var/log files equal or greater than 10 megabytes ending with .old or .log.gz
  ansible.builtin.find:
    paths: /var/log
    patterns: '*.old,*.log.gz'
    size: 10m

# Note that YAML double quotes require escaping backslashes but yaml single quotes do not.
- name: Find /var/log files equal or greater than 10 megabytes ending with .old or .log.gz via regex
  ansible.builtin.find:
    paths: /var/log
    patterns: "^.*?\\.(?:old|log\\.gz)$"
    size: 10m
    use_regex: yes

- name: Find /var/log all directories, exclude nginx and mysql
  ansible.builtin.find:
    paths: /var/log
    recurse: no
    file_type: directory
    excludes: 'nginx,mysql'

# When using patterns that contain a comma, make sure they are formatted as lists to avoid splitting the pattern
- name: Use a single pattern that contains a comma formatted as a list
  ansible.builtin.find:
    paths: /var/log
    file_type: file
    use_regex: yes
    patterns: ['^_[0-9]{2,4}_.*.log$']

- name: Use multiple patterns that contain a comma formatted as a YAML list
  ansible.builtin.find:
    paths: /var/log
    file_type: file
    use_regex: yes
    patterns:
      - '^_[0-9]{2,4}_.*.log$'
      - '^[a-z]{1,5}_.*log$'

- name: Find file containing "wally" without necessarily reading all files
  ansible.builtin.find:
    paths: /var/log
    file_type: file
    contains: wally
    read_whole_file: true
    patterns: "^.*\\.log$"
    use_regex: true
    recurse: true
    limit: 1

[1mRETURN VALUES:[0m

   examined  Number of filesystem objects looked at
        returned: success
        sample: 34
        type: int

   files   All matches found with the specified criteria (see stat
           module for full output of each dictionary)
        returned: success
        sample: [{'...': '...', checksum: 16fac7be61a6e4591a33ef4b729c5c3302307523, mode: '0644',
            path: /var/tmp/test1}, {'...': '...', path: /var/tmp/test2}]
        type: list

   matched  Number of matches
        returned: success
        sample: 14
        type: int

   skipped_paths  skipped paths and reasons they were skipped
        returned: success
        sample:
          /laskdfj: '''/laskdfj'' is not a directory'
        type: dict

