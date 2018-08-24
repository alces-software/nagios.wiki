# Nagios Repository Structure

### Directories

nagios-plugins : contains the checks
nrds : contains the nrds client and a directory containing config files for various monitoring profiles
deps : contains other files that checks are dependent on (such as status files and other scripts)
crontasks : contains some cronfiles (will be moved in to deps)

### Files
 
installation scripts
auxiliary scripts for administrative tasks : e.g. updating tokens on config files, bulk adding of hosts to nagios core