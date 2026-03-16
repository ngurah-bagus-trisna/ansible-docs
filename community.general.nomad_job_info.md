> MODULE [1mcommunity.general.nomad_job_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/nomad_job_info.py)

  Get info for one Nomad job.
  List Nomad jobs.

[1mOPTIONS[0m (red indicates it is required):

   client_cert  Path of certificate for TLS/SSL.
        default: null
        type: path

   client_key  Path of certificate's private key for TLS/SSL.
        default: null
        type: path

   [1mhost[0m    FQDN of Nomad server.
        type: str

   name    Name of job for Get info.
           If not specified, lists all jobs.
        default: null
        type: str

   namespace  Namespace for Nomad.
        default: null
        type: str

   port    Port of Nomad server.
        default: 4646
        type: int

   timeout  Timeout (in seconds) for the request to Nomad.
        default: 5
        type: int

   token   ACL token for authentication.
        default: null
        type: str

   use_ssl  Use TLS/SSL connection.
        default: true
        type: bool

   validate_certs  Enable TLS/SSL certificate validation.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mSEE ALSO:[0m
      * Nomad jobs documentation
           Complete documentation for Nomad API jobs.
           https://www.nomadproject.io/api-docs/jobs/

[1mREQUIREMENTS:[0m  python-nomad


[1mAUTHOR[0m: FERREIRA Christophe (@chris93111)

[1mEXAMPLES:[0m
- name: Get info for job awx
  community.general.nomad_job_info:
    host: localhost
    name: awx
  register: result

- name: List Nomad jobs
  community.general.nomad_job_info:
    host: localhost
  register: result

[1mRETURN VALUES:[0m

   result  List with dictionary contains jobs info
        returned: success
        sample: [{Affinities: null, AllAtOnce: false, Constraints: null, ConsulToken: '', CreateIndex: 13,
            Datacenters: [dc1], Dispatched: false, ID: example, JobModifyIndex: 13, Meta: null,
            ModifyIndex: 13, Multiregion: null, Name: example, Namespace: default, NomadTokenID: '',
            ParameterizedJob: null, ParentID: '', Payload: null, Periodic: null, Priority: 50,
            Region: global, Spreads: null, Stable: false, Status: pending, StatusDescription: '',
            Stop: false, SubmitTime: 1602244370615307000, TaskGroups: [{Affinities: null,
                Constraints: null, Count: 1, EphemeralDisk: {Migrate: false, SizeMB: 300,
                  Sticky: false}, Meta: null, Migrate: {HealthCheck: checks, HealthyDeadline: 300000000000,
                  MaxParallel: 1, MinHealthyTime: 10000000000}, Name: cache, Networks: null,
                ReschedulePolicy: {Attempts: 0, Delay: 30000000000, DelayFunction: exponential,
                  Interval: 0, MaxDelay: 3600000000000, Unlimited: true}, RestartPolicy: {
                  Attempts: 3, Delay: 15000000000, Interval: 1800000000000, Mode: fail}, Scaling: null,
                Services: null, ShutdownDelay: null, Spreads: null, StopAfterClientDisconnect: null,
                Tasks: [{Affinities: null, Artifacts: null, CSIPluginConfig: null, Config: {
                      image: 'redis:3.2', port_map: [{db: 6379.0}]}, Constraints: null, DispatchPayload: null,
                    Driver: docker, Env: null, KillSignal: '', KillTimeout: 5000000000, Kind: '',
                    Leader: false, Lifecycle: null, LogConfig: {MaxFileSizeMB: 10, MaxFiles: 10},
                    Meta: null, Name: redis, Resources: {CPU: 500, Devices: null, DiskMB: 0,
                      IOPS: 0, MemoryMB: 256, Networks: [{CIDR: '', DNS: null, Device: '',
                          DynamicPorts: [{HostNetwork: default, Label: db, To: 0, Value: 0}],
                          IP: '', MBits: 10, Mode: '', ReservedPorts: null}]}, RestartPolicy: {
                      Attempts: 3, Delay: 15000000000, Interval: 1800000000000, Mode: fail},
                    Services: [{AddressMode: auto, CanaryMeta: null, CanaryTags: null, Checks: [
                          {AddressMode: '', Args: null, CheckRestart: null, Command: '', Expose: false,
                            FailuresBeforeCritical: 0, GRPCService: '', GRPCUseTLS: false,
                            Header: null, InitialStatus: '', Interval: 10000000000, Method: '',
                            Name: alive, Path: '', PortLabel: '', Protocol: '', SuccessBeforePassing: 0,
                            TLSSkipVerify: false, TaskName: '', Timeout: 2000000000, Type: tcp}],
                        Connect: null, EnableTagOverride: false, Meta: null, Name: redis-cache,
                        PortLabel: db, Tags: [global, cache], TaskName: ''}], ShutdownDelay: 0,
                    Templates: null, User: '', Vault: null, VolumeMounts: null}], Update: {
                  AutoPromote: false, AutoRevert: false, Canary: 0, HealthCheck: checks, HealthyDeadline: 180000000000,
                  MaxParallel: 1, MinHealthyTime: 10000000000, ProgressDeadline: 600000000000,
                  Stagger: 30000000000}, Volumes: null}], Type: service, Update: {AutoPromote: false,
              AutoRevert: false, Canary: 0, HealthCheck: '', HealthyDeadline: 0, MaxParallel: 1,
              MinHealthyTime: 0, ProgressDeadline: 0, Stagger: 30000000000}, VaultNamespace: '',
            VaultToken: '', Version: 0}]
        type: list

