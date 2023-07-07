Welcome to the DevOps wiki!

Ansible CMOT use-cases:
1. adhoc command ansiblecmd.txt, inventory.txt,playbook.yaml,index.html for default nginx content modification,cleanup.yaml

1. adhoc-1task commands -m (module script), apt script for packages, cron script for cron jobs, file scripts for file, bash script for bash files, (file=ansible commands.txt) all executed on server (digital ocean - linux hosting, aws -ec2,azure-Azure VM,gcp - GCE (Compute instances) from local machine thru SSH port 22 configuration and nginx single/multi installation from local machine as master/control node/plane since hosting the ansible installation - pip install ansible cmd to install control plane.
2. Ansible Inventory: location for all group of servers as variable that is callable/translatable iptohostname and allow remote changes with different server contents to multi servers (file=inventory.txt)