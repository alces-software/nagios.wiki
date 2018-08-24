# Nagios Repository Structure

### Directories

nagios-plugins : contains the checks
nrds : contains the nrds client and a directory containing config files for various monitoring profiles
deps : contains other files that checks are dependent on (such as status files and other scripts)
crontasks : contains some cronfiles (will be moved in to deps)

### Files
 
installation scripts
auxiliary scripts for administrative tasks : e.g. updating tokens on config files, bulk adding of hosts to nagios core

### Installation

#### cl_installnrds.sh

The cl_installnrds.sh script is run, typically (due to convenience and not necessity), from the controller node using the pdsh command.

Each node downloads and runs the cl_installnrds.sh script and the installation process begins.

cl_installnrds.sh;

1. Checks the name of the cluster it is running on.

Each cluster has its own branch, given the same name as the cluster it represents.

2. Clones the branch from the git repo with the same name as the cluster that the node running the installer script is a member of.

3. Runs installnrds.sh (which is in the nagios directory which is created as a result of the clone).

#### installnrds.sh
