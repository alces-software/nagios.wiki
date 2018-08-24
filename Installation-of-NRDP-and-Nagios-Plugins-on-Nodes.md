### Installation of NRDP and Nagios Plugins on Nodes

#### cl_installnrds.sh

The cl_installnrds.sh script is run, typically (due to convenience and not necessity), from the controller node using the pdsh command.

Each node downloads and runs the cl_installnrds.sh script and the installation process begins.
Each cluster has its own dedicated Nagios repo branch, assigned the same name as the cluster it represents.

cl_installnrds.sh;

1. Checks the name of the cluster it is running on.
2. Clones the branch from the git repo with the same name as the cluster that the node running the installer script is a member of.
3. Launches `installnrds.sh`  
4. Launches `installchecks.sh`
5. Clean up: Removes the nagios local repository.

#### installnrds.sh

installnrds.sh;

1. Checks what kind of node it is running based on the hostname (node, admin, infra, master,etc), then selects the correct monitoring profile for this machine (nodes, basic, master etc).  
2. Copies nrds.cfg, from the directory that has a name corresponding to the type of monitoring profile to be used. 
All types of monitoring profiles for a given cluster are present in the client-configs directory.  
3. Creates the Nagios user and group, creates directories, copies files in to place, adds the cron job.  

#### installchecks.sh

1. Creates the directory to contain the plugins/checks. 
2. Reads the `nrds.cfg` config file that was copied into place by `installnrds.sh`. Any checks that are listed in the `nrds.cfg` are copied in to the plugins directory.
3. Sets the correct permissions and ownership on the plugins/checks.
