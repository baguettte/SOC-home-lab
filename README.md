# SOC-home-lab
Hey there, 
One of the best ways to learn defensive security is to see an attack from both sides: launching real attack techniques and then detecting and investigating them as a defender would.
In this post I walk through the lab setup, the attacks, what the logs revealed, and the detection rules and firewall controls that would stop this attack in a real environment.

Lab Architecture
Kali Linux (VM) Attacker machine 
Windows 10 (VM)Victim machine 
Windows Host OS Hosts the virtual machines and the Elastic SIEM 
Elastic SIEM Log collection, detection, and investigation

All three systems sit on the same isolated virtual network, so no traffic touches the internet.

# First let's get the lab set-up:

you should set-up a windows 10 vm and kali machine if you don't know how just follow this steps:

for windows set-up : https://www.youtube.com/watch?v=g8E53pMrbNo

for kali set-up : https://www.youtube.com/watch?v=nUrFpNUbMpc

Lets prepare the windows machine: 

sysmon install and configuration:

download sysmon from the official website from here:
( https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon )
move the file to c: directory and unzip it.

sysmon needs to be configured to log the needed events to complete investigation, download this file : 
https://github.com/SwiftOnSecurity/sysmon-config/blob/master/sysmonconfig-export.xml
move the file to sysmon file.

now open cmd.exe and navigate to the sysmon file then type : 
**Sysmon64.exe -i sysmonconfig.xml**

verify it's working:

open cmd.exe __ write: notepad.exe
<img width="1000" height="524" alt="image" src="https://github.com/user-attachments/assets/0e5274d1-b880-4aec-90ff-9cdd12f60469" />

---

hit enter.
now from search open _event viewr_
navigate to Applications and Services Logs → _Microsoft → Windows → Sysmon → Operational_

you will find the log generated like this

<img width="1000" height="522" alt="image" src="https://github.com/user-attachments/assets/048297ff-6da1-4b91-9e9a-ffaa4d39fb2f" />

as you can see process creation log for notpad.exe existed.

you will need to download and install _suricata_, you can find it here:

https://suricata.io/download/
install the .msi file extension.

---

**Before running any attack simulations, I needed a solid logging and detection backbone. I chose Elastic Cloud over a self-hosted ELK stack on my own hardware for a few practical reasons:**


  No resource drain on my laptop. Running Elasticsearch, Kibana, and ingest pipelines locally alongside Kali and Windows VMs would compete for CPU and RAM with the very systems I'm trying to attack and monitor.
  Faster setup. Elastic Cloud gives you a ready-to-use deployment (Elasticsearch, Kibana, Fleet Server) in minutes instead of manually installing and tuning each component.
  Scalability and flexibility. I can resize the deployment, add integrations, and test detection rules without worrying about local storage or performance limits.
  Production-like environment. Most real SOCs use cloud or hybrid SIEM deployments, so this mirrors what I'd encounter professionally.

Note: Why Elastic Over Splunk for This Lab?

_I already have Splunk installed, but for this series I went with Elastic Cloud since it let me get a fully managed SIEM running in minutes without worrying about ingestion limits, so I could focus on the attacks and detections rather than the platform itself._

**Deploying Elastic Cloud**

Signed up for an Elastic Cloud free trial.

Created a new deployment using a template bundling [Security threat detection].

Selected a nearby region and launched the deployment.

Deployment went live within minutes, providing the Kibana URL and Elasticsearch endpoint needed for agent enrollment.


note: i prefer to choose [Security threat detection].

After login follow this steps for set-up:

choose your project
<img width="1000" height="181" alt="image" src="https://github.com/user-attachments/assets/e984c33a-f117-4d03-8b4d-60be5a726972" />


search for fleet

Fleet → Agent Policies and Click Create agent policy

Fill in these fields:

Name Agent policy 1

Description Windows 10 Security Monitoring Policy

Namespace default

Collect agent logs Enabled

Collect agent metrics Enabled

Good, now open the agent policy and lets add some integrations:

Click Add integration

Search system.
<img width="1000" height="438" alt="image" src="https://github.com/user-attachments/assets/fed40c85-0c59-401d-aa0e-b29c4d08ca55" />


Click Add.

Configure the settings under Where to add this integration, select your policy :Agent policy 1 .

do the same steps for [suricata, windows-security-logs]

Now to add your windows machine

click add agent

Choose the appropriate architecture:

Windows x86_64 for most Intel/AMD computers.

Windows ARM64 only for ARM-based computers.


Elastic will display the installation instructions.

copy this code and run it on powershell as admin
<img width="1000" height="586" alt="image" src="https://github.com/user-attachments/assets/e9b70ce8-d5d8-4bea-91d2-addc8c0d248b" />


now go to fleet agents and you will see your agent online like this 
<img width="1000" height="334" alt="image" src="https://github.com/user-attachments/assets/8b29fa50-20da-4c9b-b1d5-be2a11b6839d" />


now go to discovery where you can see the logs


---
