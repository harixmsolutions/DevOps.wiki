Welcome to the DevOps wiki!

1. daily cybersecurity/performance: **"sfc /scannow" **: (Powershell-admin) - Windows Resource Protection did not find any integrity violations, **"disk cleanup"** - system, memory and cache optimization, **"chkdsk"** : (cmd - admin) - Examining basic file system structure>(File record verification>Orphan file record recovery>Bad file record checking>Reparse point and Object ID verification>Security descriptor verification>Data attribute verification>USN journal verification>Windows has scanned the file system and found no problems,  - analyze and optimize drives for better efficiency by solving fragmentation issues.

Ansible Configuration management and orchestration of output from Terraform use-cases:
**Use case 1: Use of Ansible as Load balancer to serve as 1st traffic hit before splitting d traffic between 2 web servers**. 
1. adhoc command ansiblecmd.txt, inventory.txt,playbook.yaml,index.html for default nginx content modification,cleanup.yaml

1. adhoc-1task commands -m (module script), apt script for packages, cron script for cron jobs, file scripts for file, bash script for bash files, (file=ansible commands.txt) all executed on server (digital ocean - linux hosting, aws -ec2,azure-Azure VM,gcp - GCE (Compute instances) from local machine thru SSH port 22 configuration and nginx single/multi installation from local machine as master/control node/plane since hosting the ansible installation - pip install ansible cmd to install control plane.
2. Ansible Inventory: location for all group of servers as variable that is callable/translatable iptohostname and allow remote changes with different server contents to multi servers (file=inventory.txt)

**Use-case 2: use of Ansible to implement role (4 directory>4main.yamls=4roles) and nodejs for deployment of web app in a webserver using npm, nvm and pm2 (for production process management  autostart&live forever of nodejs) **
PM2 is a production process manager for Node.js applications with a built-in load balancer. It allows you to keep applications alive forever, to reload them without downtime and to facilitate common system admin tasks.

Starting an application in production mode is as easy as: can also be used to start and stop python

("npm -v": version check), apt install nodejs -y, apt-get update; command -v npm (verbose) ; ("python --version": version check) Npm and pip to package and install dependencies javascripts (NodeJS, react etc) and Python respectively

,  to affirm version of npm and python respectively

nvm:node version manager for selecting a desire verion,while npm is the node package manager that is not version selective, to install dependencies



vscode running mode of anible: if green (nothing was installed to exsiting), if not green (addiition/modification wa done)

ssh root@x.x.x.x pm2 status (to see the status of the server if up or not)

Observability using Prometheus for metrics scraping and its scraped outputs from prometheus components is configured into Grafana for visualization and monitoring:
1. setup and configuration of prometheous.io as to achieve prometheus server to pushes real time metrics running on default port 9090 via a URL x.x.x.x:9090/graph, node exporter on port: 9100 (short time data cos Grafana has to refresh its dashboards similar Broadcom AppNeta End2End Application Performance Monitoring (E2E APM used daily in a project) and not in datalake form that stores raw data for a long time)  to its real-time series database -tsdb components, which can be queried at any point-in-time using Prometheus Query Language (PromQL) components which can helps configure alerts through its alerting components by configuring violations,threshold e.g. Apdex triggered if browser took >4secs,latency, Exporters:to push metrics for availabiity incase of short-lived host (service discovery component) e.g 10mins Lambda function/auto scale servers using push/pull gateways components etc black box exporter: for icmp,tcp,udp,dns,http latency, exporter: for server related observability, mysqld exporter: to expose all forms of database observability, jmx exporters: to expose java applications using traces, spawns, prometheus.yaml file configurations

2. setup and configuration of grafana.com as to achieve several metrics input data sources through URL defauly settings configuration like prometheus server, Elastic search (ELK), Kibana, Amazon AWS Cloud Watch, App Dynamics, Jira, datadog, MySQL, postgre SQl, azure monitor,  to pushes real time metrics running on default port 3000 via a URL x.x.x.x/3000/dashboard/new/orgId=1&editPanel=1 (as the inputs is used by Grafana for its dashboards similar Broadcom AppNeta End2End Application Performance Monitoring (E2E APM used daily in a project), use-case: running queries of metrics=prometheus_http_request-total, label filters=select labels, http request response/latency,5minutes check, violation configuration, apdex metrics of <4% web access speed/latency, dashboard settings +v, free memory, uptime metrics, cpu metrics, memory metrics, last 24hour, last 5minutes , views of table or graph view, dashboard import, alert rule, frontendserver,applicationserver&backendserver=0: Normal , middlewareServer=1: firing.

3a. Setting up and use of Docker, docker desktop to manage and able to shared valid, verified and signed docker images generated from docker file written with Visual studio code. Use of Kubernetes in Docker (KIND), Podman as lightweight alternative to heavy memory/processor demanding Docker Desktop.

3b. creation and deployment of application to Docker: use of Visual studio code to write docker text file named - docker (with docker icon auto-selected), FROM node:18 (existing and already created base image by someone else on dockerhub.com to use for create a similar use case i.e node app)>>WORKDIR /app/ (to create the working directory for the docker app to store)>> copy . /app/ (to copy all the content of the existing written apps and codes e.g package-lock.json, package.json, index.js, dev.yaml(git hub actions file) etc into /app/ working directory>>run npm install (to install all nodejs dependencies = node_modules in the /app/location for environment perfect intra-operability)>>EXPOSE 3000 (to expose the port to which the node application is running on nodejs run by default on port 3000 i.e. http://localhost:3000 or https://x.x.x.x:3000 etc, but customizable to any random port number if security needs to be achieved)>>CMD ['npm','start'] (to start the node application being the final step to lead to docker building with docker build -t harixmpipeline:v1 (to build the docker file into a docker image)>>git add . (to add all relevant update of files to git ready for commit)>>git commit -m "software updates/new release/new version/typo correction/clean code update">>git push https://github.com/harixmsolutions/DevOps (to push the code to the github actions pipeline (cloud easy to manage and configure CICD pipelining alternative to jenkins (to manual with lots of configurations) and pipeline starts to build, test and package the app base on devops lifecycle plan-code-build-test-package-release-operate-monitor (PCBTPROM).

4. Github acions: https://github.com/marketplace, https://hub.docker.com/search?image_filter=official&q= (official docker images), https://github.com/nodejs/docker-node/blob/main/Dockerfile-debian.template (github action via linux scripts), https://github.com/nodejs/docker-node/tree/main (node js docker image and github actions), https://github.com/marketplace/actions/setup-docker (docker setup on github actions), https://github.com/docker/setup-buildx-action (docker build x setup on github actions), https://docs.docker.com/engine/install/ubuntu/ (complete manual and ste-by-step process of installing docker), https://github.com/actions?q=&type=all&language=&sort= (all existing github action that can be used free of charge), github secrets (to add encrypt username and password (non-plain text of another environment for easy interchange and deployment e.g. after github action completes successfully its build, test and package and no error, it should send the docker image to my shareable, private/public hub.docker.com using harixmsolutions/xxxx so it can be usable by the public if public or by my team-mate or only me if private) as a registry=location to keep something.

Deployment: blue/green and canary, its a release process, to direct traffic using load balancer or DNS to implement blue/green deployment, canary strategy to gradually rolling out codes to some sets users/servers of a set of regions, before another regions.

k8s: container orchestration and mgt tools to manage clusters (set of containers=running instance of built docker image) and in the environ we do not call docker images anymore but pods, which is smallest unit of containers, k8s services: services,etcd etc, k8s stage is gotten to when we start using kubectl commands, while docker compose can be used to achieve k8s also, but docker compose is when we start using compose commands, while docker stage is when we are using docker file,docker build -t, docker run, docker hub etc.

 Secret managment: achieve using github secrets if dealing with cicd pipeline with github actions (github actions>settings>environment variables>{{user name= secret>password = secrets}}>save and used in github action codes in secret and non-exposed or plain text nor hardcoded. AWS secret Managers can also be used similar to the github action explanation or using Hashicorp vaults: when trying to implement Iac across multi cloud infra provisioning etc.

containervsVM:oracle virtualbox=hyperv: used to create VMs, 3 VMs =3 OS, 100 containers 1same linux kernel. 
whats CICD: CInt:code to 1 single repo, CDel:auto: get to production straight, Cdep:need manual approval e.g. serviceNow(SNOW) before it gets to production, etc
GitVSSVN: Git used distributed - many repos differently for all developers, cloud-based, SVN: is centralized only one repo for all developers
popular Iac tools: terraform,ansible,cloudformation,ARM/xxxxx, google template
what is devops and its core principles=CICD,automation,collaboration,synery,faster producton to mkt,bottleneck elimination.

to get startup fundings: Y combinator, startup directory>year 2022-2024, check hiring, check founder and cold mail the ceo for work for free, intern or junior devops for 2months, follow the money and funding.
2. Techstars
3. linkedin: YC/Techstars search>click people>message all co-founders
4. talentql

Dpof ral-life project:Tools: vscode installation on linux: sudo snap install --classic code>
1. successful registration of domain name on AWS route53 with creation of Name server and Start of Authority (DNS Record) for hosting.
2. installation in Linux ubuntu 20.04.5 LTS of Let's Encrypt tool - certbot for SSL of the registered AWS route 53 domain name 
2a. sudo apt-get update>sudo apt-get install software-properties-common>sudo add-apt-repository ppa:certbot/certbot>sudo apt-get update>
sudo apt-get install python-certbot-nginx (deprecated) now sudo apt-get install python3-certbot-nginx
3. Terraform Infrastructure as Code infra definition for auto config and deployment on AWS (ongoing)

