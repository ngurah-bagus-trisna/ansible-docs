> MODULE [1mcommunity.general.jboss[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/jboss.py)

  Deploy applications to JBoss standalone using the filesystem.

[1mOPTIONS[0m (red indicates it is required):

   deploy_path  The location in the filesystem where the deployment
                scanner listens.
        default: /var/lib/jbossas/standalone/deployments
        type: path

   [1mdeployment[0m  The name of the deployment.
        type: str

   src     The remote path of the application ear or war to deploy.
           Required when `state=present'.
           Ignored when `state=absent'.
        default: null
        type: path

   state   Whether the application should be deployed or undeployed.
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

[1mNOTES:[0m
      * The JBoss standalone deployment-scanner has to be
        enabled in `standalone.xml'.
      * The module can wait until `deployment' file is
        deployed/undeployed by deployment-scanner. Duration of
        waiting time depends on scan-interval parameter from
        `standalone.xml'.
      * Ensure no identically named application is deployed
        through the JBoss CLI.

[1mSEE ALSO:[0m
      * WildFly reference
           Complete reference of the WildFly documentation.
           https://docs.wildfly.org

[1mAUTHOR[0m: Jeroen Hoekx (@jhoekx)

[1mEXAMPLES:[0m
- name: Deploy a hello world application to the default deploy_path
  community.general.jboss:
    src: /tmp/hello-1.0-SNAPSHOT.war
    deployment: hello.war
    state: present

- name: Update the hello world application to the non-default deploy_path
  community.general.jboss:
    src: /tmp/hello-1.1-SNAPSHOT.war
    deploy_path: /opt/wildfly/deployment
    deployment: hello.war
    state: present

- name: Undeploy the hello world application from the default deploy_path
  community.general.jboss:
    deployment: hello.war
    state: absent

