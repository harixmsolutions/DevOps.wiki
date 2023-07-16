Welcome to the DevOps wiki!

1. daily cybersecurity/performance: **"sfc /scannow" **: (Powershell-admin) - Windows Resource Protection did not find any integrity violations, **"disk cleanup"** - system, memory and cache optimization, **"chkdsk"** : (cmd - admin) - Examining basic file system structure>(File record verification>Orphan file record recovery>Bad file record checking>Reparse point and Object ID verification>Security descriptor verification>Data attribute verification>USN journal verification>Windows has scanned the file system and found no problems,  - analyze and optimize drives for better efficiency by solving fragmentation issues.

Ansible Configuration management and orchestration of output from Terraform use-cases:
**Use case 1: Use of Ansible as Load balancer to serve as 1st traffic hit before splitting d traffic between 2 web servers**. 
1. adhoc command ansiblecmd.txt, inventory.txt,playbook.yaml,index.html for default nginx content modification,cleanup.yaml

1. adhoc-1task commands -m (module script), apt script for packages, cron script for cron jobs, file scripts for file, bash script for bash files, (file=ansible commands.txt) all executed on server (digital ocean - linux hosting, aws -ec2,azure-Azure VM,gcp - GCE (Compute instances) from local machine thru SSH port 22 configuration and nginx single/multi installation from local machine as master/control node/plane since hosting the ansible installation - pip install ansible cmd to install control plane.
2. Ansible Inventory: location for all group of servers as variable that is callable/translatable iptohostname and allow remote changes with different server contents to multi servers (file=inventory.txt)

**Use-case 2: use of Ansible to implement role (4 directory>4main.yamls=4roles) and nodejs for deployment of web app in a webserver using npm, nvm and pm2 (for production process management  autostart&live forever of nodejs) **
PM2 is a production process manager for Node.js applications with a built-in load balancer. It allows you to keep applications alive forever, to reload them without downtime and to facilitate common system admin tasks.

Starting an application in production mode is as easy as: can also be used to start and stop pythin

npm -v

nvm:node version manager for selecting a desire verion,while npm is the node package manager that is not version selective, to install dependencies

apt install nodejs -y, apt-get update; command -v npm (verbose)

vscode running mode of anible: if green (nothing was installed to exsiting), if not green (addiition/modification wa done)

ssh root@x.x.x.x pm2 status (to see the status of the server if up or not)

Observability using Prometheus for metrics scraping and its scraped outputs from prometheus components is configured into Grafana for visualization and monitoring:
1. setup and configuration of prometheous.io as to achieve prometheus server to pushes real time metrics (short time data cos Grafana has to refresh its dashboards similar Broadcom AppNeta End2End Application Performance Monitoring (E2E APM used daily in a project) and not in datalake form that stores raw data for a long time)  to its real-time series database -tsdb components, which can be queried at any point-in-time using Prometheus Query Language (PromQL) components which can helps configure alerts through its alerting components by configuring violations,threshold e.g. Apdex triggered if browser took >4secs,latency, Exporters:to push metrics for availabiity incase of short-lived host (service discovery component) e.g 10mins Lambda function/auto scale servers using push/pull gateways components etc black box exporter: for icmp,tcp,udp,dns,http latency, exporter: for server related observability, mysqld exporter: to expose all forms of database observability, jmx exporters: to expose java applications using traces, spawns, prometheus.yaml file configurations