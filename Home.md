# Nagios - Cluster and Host Monitoring Configuration

# Contents

1. Google Docs Cluster Check Matrix  
2. [New Cluster Configuration](https://github.com/alces-software/nagios/wiki#2-new-cluster-configuration)  
    1. Clone the Nagios Repository  
    2. Create a New branch and Customse Configuration  
    3. Issuing a New Token  
3. [Add a Cluster to Monitoring](https://github.com/alces-software/nagios/wiki#3-add-a-cluster-to-monitoring)
    1. Create a New Host Group Object Definition  
    2. Create a New Host Object Definition  
    3. Update Nagios Service Main Configuration  
    4. Install NRDS Clients on Machines to be Monitored  
4. [Adding a Host to Monitoring](https://github.com/alces-software/nagios/wiki#4-adding-a-host-to-monitoring)  
    1. Adding a Host to Monitoring - Server Side Configuration  
    2. Adding a Host to Monitoring - Client Side Configuration     
5. [Adding Hardware Service Checks to Hosts](https://github.com/alces-software/nagios/wiki#5-adding-hardware-service-checks-to-hosts)
6. [Adding a Service Check to a Host](https://github.com/alces-software/nagios/wiki#6-adding-a-service-check-to-a-host)
    1. Adding Service Checks to Hosts - Server Side Configuration
    1. Adding Service Checks to Hosts - Client Side Configuration
7. [Updating an Existing Check](https://github.com/alces-software/nagios/wiki#updating-an-existing-check)
8. Other dependencies
    1. Check Dirvish
9. [Troubleshooting](https://github.com/alces-software/nagios/wiki#9-Troubleshooting) 

Notes:
  
_text enclosed in angular brackets, refers to parameters that are specific to the use case. e.g. Where <cluster> appears in this document, replace with a cluster name of interest, e.g. laplace or hamilton._

  
## 2 New Cluster Configuration  
  
### 2.1. Issuing a new Token  
  
On the Nagios Server, open the NRDP server configuration file:  

    vi /usr/local/nrdp/server.config.inc.php
  
In add a new token to the authorized_tokens array. Make sure the previous token has is enclosed by "" (double quotes) and has a , (comma) delimiting tokens. Make sure there is no , (comma) after the double quote closing <NEW TOKEN>.  
  
    $cfg['authorized_tokens'] = array(
        //"mysecrettoken",  // <-- not a good token
        //"90dfs7jwn3",   // <-- a better token (don't use this exact one, make your own) 
        "<TOKEN 1>",
        "<TOKEN 2>",
        "<NEW TOKEN>"
    `); 
  
### 2.2. Clone the Nagios Repository  
  
Each cluster's configuration files are maintained in a dedicated branch of the nagios repository.   
  
     git clone <url>  

### 2.3. Create a new branch  
  
    cd nagios
    git checkout -b <cluster> 
    
### 2.4. Update Monitoring Configuration for each Cluster Profile.  
  
First, ensure that the nrds.cfg file in each profile is updated with the new token that was added in section 0.1 above.
  
This monitoring configurations depend on which checks are required on each machine. The directory nrds/client-configs contains a set of directories, that each refer to a type of configuration profile.  
enter this directory and customise it's containing nrds.cfg file to apply the necessary checks for the new cluster.  
  
The information on which checks should be present should be obtained from the google spreadsheet "Nagios Check Matrix for Clusters".  
  
     ./update_token.sh <NEW TOKEN>
  
The nrds.cfg file will now contain the new token.  

2.5. Update the new branch

    # git add *  
    # git commit -m "First configuration for <cluster>"  
    # git push origin <cluster>  
    
The configurations are now in place for the new cluster.   

  
## 3. Add a Cluster to Monitoring  

In this section, a new 'Host Group' is created and assigned a Controller as its initial host member.   

## 3.1. Create a New Host Group Object Definition  

Host Group objects are used to represent clusters in Nagios.  

### 3.1.1. Log in as root, to flightcenter-nagios2  

### 3.1.2 Create a directory to store the object definitions specific to a cluster.  

    mkdir /usr/local/nagios/etc/objects/<cluster>  

### 3.1.3. Set the ownership of the directory:  

    chown -R nagios:nagios /usr/local/nagios/etc/objects/<cluster>

### 3.1.4. Create a new config file that contains the hostgroup file.  

You will copy a template for a hostgroup file:  

    cp /usr/local/nagios/etc/objects/generic-cluster/CLUSTER-hostgroup.cfg /usr/local/nagios/etc/objects/<cluster>/<cluster>-hostgroup.cfg 
    
### 3.1.5. Replace the CLUSTER placeholders in the new file with suitable values:  

    sed -i 's/CLUSTER/<cluster>/g' <cluster>-hostgroup.cfg
    
Example: Replace placeholders in a new Cluster's hostgroup object definition file with the cluster's details:  

## 3.2. Create a Host Object Definition for the Controller  

The controller will be the initial member of the host group.

### 3.2.1. Create a directory to store the host object definitions:

    mkdir /usr/local/nagios/etc/objects/<cluster>/hosts
    cd /usr/local/nagios/etc/objects/<cluster>/hosts
    
### 3.2.2 Copy the generic-cluster's controller host definition file:

     cp /usr/local/nagios/etc/objects/generic-cluster/hosts/controller.pri.CLUSTER.cfg /usr/local/nagios/etc/objects/<cluster>/hosts/controller.pri.<cluster>

### 3.2.3. Replace the placeholders for the new controller object's details:
    
    sed -i 's/CLUSTER/<cluster>/g' /usr/local/nagios/etc/objects/<cluster>/hosts/controller.pri.<cluster>

## 3.3. Update Nagios Service Configuration

### 3.3.1. Open the main Nagios config file:

    vi /usr/local/nagios/etc/nagios.cfg

### 3.3.2. Insert the following lines to the config file, beneath the text: # Alces Object Definitions

    cfg_dir=/usr/local/nagios/etc/objects/<cluster>

### 3.3.3. Run a sanity check on the syntax and structure of the updated configuration:

     /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg

The new object definitions should be found and no errors should be present. Correct any that arise before attempting to restart Nagios.

### 3.3.5. Restart Nagios:

    systemctl restart nagios && tail -f /usr/local/nagios/var/nagios.log

Note: && tail -f /usr/local/nagios/var/nagios.login is OPTIONAL and is useful to check the Nagios log file to verify processing.

### 3.3.6. Check the web UI 

Navigate to https://flightcenter-nagios2/nagios and navigate to Host Groups in the menu pane to the left of the screen. You will notice, that there is now a new Host Group named <cluster> with a single host named controller. At this point data for this host will be pending as no checks will have been run on the controller.

The next stage is to install the NRDP client on to the controller, so that passive checks will be performed and sent to the NRDP Server: flightcenter-nagios2


## 3.4. Install NRDS Clients on Machines to be Monitored

### 3.4.1. SSH to the controller of the cluster that will be monitored by flightcenter-nagios2.

    ssh <cluster>
    
### 3.4.1. Download NRDP Client Installation files:

    curl https://raw.githubusercontent.com/alces-software/nagios/master/cl_installnrds.sh | /bin/bash
    
Installation of the Client side checks is now complete. Pay attention over the next few minutes to the Nagios Web UI/Slack for updated messages.


## 4. Adding a Host to Monitoring

Preconditions:
1. Complete (The cluster a node is a member of must have already been added to monitoring).

## 4.1 Adding a Host to Monitoring - Server Side Configuration

### 4.1.1. Log in to flightcenter-nagios2 as root and change directory to the Nagios Objects directory:

    ssh root@nagios2
    cd /usr/local/nagios/etc/objects

### 4.1.2. Run the following command:

    ./sv_add-host-to-hostgroup.sh <short hostname>.pri.<cluster>
    
### 4.1.3. Run a sanity check on the Nagios Configuration to ensure the syntax and structure is valid:

    /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
    
### 4.1.3. Restart the Nagios Service:

    systemctl restart nagios && tail -f /usr/local/nagios/var/nagios.log
    
Login to the Nagios UI on https://flightcenter-nagios2.alces-flight.com/nagios and confirm that the new host is visible under the 'Host Groups' section on the navigation menu.
    
You will then be able to see the new Host in the UI, under the list of hosts, with its hostname shown and a status of PENDING.

### 4.2. Adding a Host to a Cluster - Client Side Configuration

### 4.2.1. Log in to controller of the cluster, that the new host to be monitored is a member of:

    ssh <cluster>

### 4.2.2. Run the following command:

pdsh -w <short hostname of the target host> 'curl https://raw.githubusercontent.com/alces-software/nagios/master/cl_installnrds.sh | /bin/bash'

**********************************************************************************************************************
`Example: Remotely executing the install script on a cluster member (the slurmaster) via the controller.`
`**********************************************************************************************************************
[root@controller [nextgen2] ~]# pdsh -w infra02 'curl https://raw.githubusercontent.com/alces-software/nagios/master/cl_installnrds.sh | /bin/bash'`
`**********************************************************************************************************************

## 4.3. Adding Multiple Hosts to a Cluster - Server Side Configuration

### 4.3.1. Obtain list of cluster member's short hostnames

Log in to the controller of the cluster to be monitored and run:

    nodeattr -n <gender>
    
Example: Obtaining a list of nodes and adding two nodes at once to Nagios Server Configuration

[root@controller [nextgen2] ~]# nodeattr -n all
admin01
admin02
infra01
infra02
login1
login2
master1
node01
.
.
.

Two nodes to be added: admin01 and admin02:, 

### 4.3.2. Copy the names of the nodes to be added to a new file on the Nagios Server:

    cd /usr/local/nagios/etc/objects
    
    vi newhosts.txt
    
    Paste the nodes in to the newhosts.txt file, then save and close the file.
    
### 4.3.3. Run the following script:

    ./sv_add-hosts-to-hostgroup.sh <name of file> <cluster>
    
The existence of the config files which contain host definitions for these hosts can be verified by navigating to:
    
    cd /usr/local/nagios/etc/objects/<cluster>/hosts
    ls -l
    
    Verify that the new files are present. 
    
### 4.3.4. Run a syntax check on the Nagios config file:

    /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
    
### 4.3.5. Restart nagios:

    systemctl restart nagios && tail -f /usr/local/nagios/var/nagios.log


## 4.4. Adding Multiple Hosts to a Cluster - Client Side Configuration

### 4.4.1. Log in to controller of the cluster, that the new host to be monitored is a member of:

    ssh <cluster>

### 4.4.2. Download and Install Checks:

pdsh <command to add multiple hosts> 'curl https://raw.githubusercontent.com/alces-software/nagios/master/cl_installnrds.sh | /bin/bash'

The client side installation is now complete.

## 5. Adding Hardware Service Checks to Hosts

Hardware checks work the same as software checks, however they have dependencies on third party applications that obtain information about the hardware.
For these to be run by the nagios user requies the nagios user to have its privileges elevated. This is done in a limited way as follows:

## 5.1. Privilege Escalation for the Nagios User

### 5.1.1. Grant Permission for Nagios to run commands as sudo.

    visudo

### 5.1.2. Add MONITORS Command List

Add the following to the Command Aliases section, labelled: ## Command Aliases

    Cmnd_Alias MONITOR = /opt/MegaRAID/MegaCli/MegaCli64 -ldinfo *, /usr/sbin/crm_mon -s, /usr/sbin/multipath -ll, /usr/bin/ipmitool sensor, /usr/bin/SMcli -d -v, /usr/bin/ipmitool sel elist

### 5.1.3. Grant the Nagios user sudo privileges for the MONITORS Commands

Append the following line to the (bottom) the file, just beneath, #includedir /etc/sudoers.d:

    nagios    ALL=(ALL)       NOPASSWD: MONITOR

## 5.2. Installing ipmi-tool

The ipmi-tool is used to query nodes for various hardware properties. Currently we use this to monitor CPU core temperature and ECC memory information.

### 5.2.1. Check if ipmi-tool is installed

You can query the local machines yum database, to see whether the package is already installed:

    yum info freeipmi
    
Installed Packages
Name        : freeipmi
Arch        : x86_64
Version     : 1.5.7
Release     : 2.el7
Size        : 9.9 M
**Repo        : installed**
**From repo   : base**

    As above, if already installed, the metadata of the package should show that it is a) "**Repo : installed**" and b) "From **Repo : base**. You can skip to step 4.2.4.

### 5.2.2. Install ipmi-tool

On some machines, the epel yum repository is installed. The ipmi tool should be installed from the centos-7-base repository and NOT the epel repository.

    yum --disablerepo epel install freeipmi

If yum returns with an error and the output is: EPEL is not found, run the following:

    yum -y install freeipmi
    
### 5.2.3. Add authentication details to freeipmi
    
Modify the freeipmi config and set the username and password. 

    vi /etc/freeipmi/freeipmi.conf
    
Add the two lines:

    username admin
    
below the # username myusername sample entry (commented out)
    
    password <password>
    
below the # password mypassword sample entry (commented out)
    

### 5.2.4. Add the script to retrieve IPMI sensor output

This script will be run on CONTROLLER machines.

Place the script named: alces-ipmi-check into the /etc/cron.hourly. This script runs with root permissions. The directories it creates are owned by nagios, however the files that are written to them via the ipmi tools (sensors and sel), are owned by root. Nagios does have read permissions, so this should pose no problems in terms of accessing the data for passive checks.

    cd /etc/cron.hourly

    vi alces-ipmi-check

Paste the following:

    #!/bin/bash
    # script to retrieve IPMI sensors output

    export PATH=/opt/metalware/opt/pdsh/bin:/opt/metalware/opt/genders/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:  /usr/bin:/root/bin

    [[ ! -x /opt/metalware/opt/genders/bin/nodeattr ]] && exit 0
    [[ ! -d /var/spool/nagios/ipmi-check ]] && mkdir -p /var/spool/nagios/ipmi-check && chown -R nagios /var/spool/nagios/ipmi-check
    [[ ! -d /var/spool/nagios/ecc-check ]] && mkdir -p /var/spool/nagios/ecc-check && chown -R nagios /var/spool/nagios/ecc-check

    . /etc/profile

    for node in `nodeattr -s compute` `nodeattr -s storage` master1 master2`
    do
       ipmi-sensors -f -D LAN_2_0 -h $node.bmc > /dev/null 2>&1
       ipmi-sensors -D LAN_2_0 -h $node.bmc > /var/spool/nagios/ipmi-check/$node.ipmi.out 2>&1
       `ipmi-sel -D LAN_2_0 -h $node.bmc 2> /dev/null > /var/spool/nagios/ecc-check/$node.ecc.out 2>&1
    done

Now save and close.

### 5.2.5 Verify The Script Runs Correctly

    ./alces-ipmi-check

Check that: 
1) /var/spool/nagios/ecc-check appears and contains files: <host>.ecc.out and each of these files has correct content.
2) /var/spool/nagios/ipmi-check appears and contains files <host>.ipmi.out and each of these files has the correct content.

## 5.3. Storage Checks

Before running the Nagios check under cron, find the commands that are dependencies and ensure they run OK.

Exactly which storage checks to run, will depend on the type of hardware the cluster is using.

### Dell Hardware

### 5.3.1. Installing MegaCli

#### 5.3.1.1. Install MegaCli via yum:

    yum install MegaCli
    
Nothing else is required. The Nagios check scripts are written to use this tool directly.

## 5.4. Corosync

## 5.5. Multipath

## 5.6. dellMDarray

### HP Hardware

## 5.3.1 hpssacli

To be added.

## 6. Adding a Service Check to a Host

_Efforts are underway to automate most of the steps below, until this is available, the manual steps are given as follows_

### 6. Adding a Service Check to a Host - Client Side Configuration

Log in to flightcenter-nagios2

Open the file containing the object definition for the host you wish to add a service to:

    vim /usr/local/nagios/etc/objects/<cluster>/hosts/<host to add a check to>.cfg

Add the following to the file:

_Remember: the string used for the service_description corresponds to the string enclosed in square brackets for the command entry in the client's nrds.cfg. If these strings do not match,then when passive data arrives at the NRDP server, Nagios will not be apply this data to any objects, and a false positive alert will be triggered._

    define service {
            use                     passive_service
            host_name               <hostname>
            service_description     Check <Name of check>
    }

For example:

    define service {
            use                     passive_service
            host_name               node777.pri.csf3
            service_description     check_ismounted
    }

Run a check on the Nagios configuration that has just been updated:

    /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg

Restart Nagios

   systemctl restart nagios
   
### 6. Adding a Service Check to a Host - Client Side Configuration

Ensure that the current branch is the branch for the cluster with the member you wish to add a service check for. Check this using

    git branch

If you need to switch to another branch:

    git checkout <cluster>

Open the nrds.cfg for the monitoring configuration profile this host should be a member of

    vim nrds/client-configs/<profile>/nrds.cfg

Add the check to the list of Check commands in the config file:

    command[Check <name>]=/usr/local/nagios/libexec/check_<name> [arguments] 

Add to git

    git add *
    git commit -m "Added check <Check name> to <profile>"
    git push origin <cluster>

Login to the machine you wish to add the check to. 

    ssh <cluster>
    ssh <machine>

Update the NRDS config on the machine:

    cd /usr/local/nrdp/clients/nrds
    curl -O https://raw.githubusercontent.com/alces-software/nagios/master/nrds/client-configs/masters/nrds.cfg

Download the plugin from the masters branch:

    curl -O https://raw.githubusercontent.com/alces-software/nagios/master/nagios-plugins/<Check name>

## Updating an Existing Check

To update an existing check, use the following procedure:

Ensure you are in the correct branch

    git branch

Make your edit or replacement upon the check of interest.

Add to git

    git add check_<check-to-update>
    git commit -m "<Commit message>"
    git push origin <cluster>

You will then need to change to ALL other branches and perform the same process...

    git branch  
    git checkout <next cluster> 

Then repeat the previous set of instructions.

Login to the cluster you would like to make the update to

    ssh <cluster>

Run the update_check.sh command:

    /usr/local/nrdp/clients/update_check.sh <check_name>


## Other Dependencies

### Check Dirvish

The dependencies for this check are:

* /etc/cron.d/dirvish - A cron task which launches the cron job
* /etc/dirvish/dirvish-cronjob - The cronjob that is run
* /var/spool/nagios - The directory containing the dirvish.out file that is checked
* /var/spool/nagios/check_dirvish - A check_dirvish script that exists in the /var/spool/nagios directory.
* /var/spool/nagios/dirvish.status - A status file used to prevent dirvish from repeatedly sending notifications in failure. Contains a flag "check_dirvish_status". When set to 0, the check_dirvish, will exit. When set to 1 (by the dirvish-cronjob), check_dirvish will proceed to check, then set it back to zero. 

## 7. Troubleshooting

Useful information can be found from the following:

/usr/local/nagios/var/nagios.log (To check the server side Nagios log file)
/var/log/cron (To check the client side cron log to ensure that the scheduled task is being run)
crontab -u nagios -l ; verify that the cron job is present in the nagios user's cron file

### 7.1. Sending Custom Messages to NRDP Server/Nagios Server/flightcenter-nagios2

On each client, there is a script named: send_nrdp.sh

This is the script that is actually used (by the Perl script run under cron), to send data to the flightcenter-nagios2.

It is useful to use this to send custom commands to the server, e.g. for simulating issues.

e.g. 

Required:
    -u,    URL of NRDP server.  Usually http://<IP_ADDRESS>/nrdp/
    -t,    Shared token.  Must be the same token set in NRDP Server

Options:
    Single Check:
        -H    host name
        -s    service name
        -S    State
        -o     output

    ./send_nrdp.sh -u https://10.78.0.31/nrdp -t <TOKEN> -H controller.pri.csf3 -s "<SERVICE DESCRIPTION>" -S1 -o "Test!"

This will force the Check Load service monitor in to a HARD WARNING state. Recovery (OK), will lead it back in to a HARD OK state.

If the service is resumed, the status will transition immediately to HARD OK.

## 7.2. Updating a Token for a live cluster

Test the token before updating!

    ./send_nrdp.sh -u https://10.78.0.31/nrdp -t <NEW TOKEN> -H controller.pri.nextgen2 -s "<SERVICE DESCRIPTION>" -S0 -o "Token change test"


./send_nrdp.sh -u https://10.78.0.31/nrdp -t <NEW TOKEN> -H controller.pri.<CLUSTER> -s "Check Host" -S0 -o "Token change test"

### 7.2.1. Login to the controller of the cluster.

    ssh <cluster>

### 7.2.2. Run the following command:

    ./scp_to_group update_tokens.sh <gender>

### 7.2.3. Run the token updater on each node:

    pdsh -g <gender> '/root/update_tokens.sh <NEW TOKEN>'
    
### 7.2.4. Remove the token updater:

    pdsh -g <gender> 'rm -f /root/update_tokens.sh'

# 7.4 Message: Peer;s certificate issuer has been marked as not trusted by the user. 

Run
 
    export HTTPS_PROXY=http://10.78.0.10:3128; export HTTP_PROXY=$HTTPS_PROXY

Retry original command.