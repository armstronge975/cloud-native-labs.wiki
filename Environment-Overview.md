Environment Overview
You will be interacting with an OpenShift 3.9 cluster that is running on Amazon Web Services. During the lab you will also install Container-Native Storage 3.9. The complete environment consists of the following systems:

1 master node

1 infrastructure node

6 "application" nodes

3 will run workload and the initial Container Native Storage instances

3 will be added to the cluster later

1 server running Red Hat Identity Management (IdM, for LDAP authentication)

Table 1. Lab Environment Overview
Role	Internal FQDN
Master Node

master.internal.aws.testdrive.openshift.com

Infrastructure Node

infra.internal.aws.testdrive.openshift.com

Application Node #1

node01.internal.aws.testdrive.openshift.com

Application Node #2

node02.internal.aws.testdrive.openshift.com

Application Node #3

node03.internal.aws.testdrive.openshift.com

Application Node #4

node04.internal.aws.testdrive.openshift.com

Application Node #5

node05.internal.aws.testdrive.openshift.com

Application Node #6

node06.internal.aws.testdrive.openshift.com

IdM Server

idm.internal.aws.testdrive.openshift.com

All addresses are internal to the lab environment. The only system you publicly access via SSH and the browser is the OpenShift Master node:

Table 2. Public Lab Access
Role	Public FQDN
Master Node

master.737940372007.aws.testdrive.openshift.com

You will be installing OpenShift Container Platform v3.9 using the advanced installation method, which involves executing various Ansible playbooks. You will also install Container Native Storage v3.9.

Note that references to product documentation will be specifically pointing to the 3.9 versions, but newer software and documentation versions may be available.

How to get support
In case of technical or functional problems please reach out to openshift-ops-testdrive@redhat.com. This is a ticket based system where you will be able to reach the authors and supporters of this Test Drive Experience.

Conventions
You will see various code and command blocks throughout these exercises. Some of the command blocks can be copy/pasted directly. Others will require modification of the command before execution. If you see a command block with a red border (see below), the command will require slight modification.

some command to modify
Logging in
Most of the exercises in this lab will be facilitated using the OpenShift command line client on the master node. For convenient access to the master’s command line we provide a web-based SSH console: http://ssh.737940372007.aws.testdrive.openshift.com:8080/ssh/host/master.internal.aws.testdrive.openshift.com

Use the user name cloud-user and the password qwikLABS-L121-23896 when prompted.

webssh login
Figure 1. SSH Console Login
If you prefer to use an SSH client on your system you can do that too, using the same credentials:

ssh -l cloud-user master.737940372007.aws.testdrive.openshift.com
Once you are logged in you end up on the OpenShift Master Node:

[cloud-user@master ~]$
The cloud-user account has password-less sudo privileges and SSH login on all systems using internal addressing from the table above.
