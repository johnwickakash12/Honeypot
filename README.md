Markdown
# AWS EC2 Threat Intelligence Node (Cowrie SSH Honeypot)

A production-ready SSH threat intelligence node deployed on AWS EC2 using a modern, containerized Cowrie installation framework. This repository tracks configuration files, deployment playbooks, and security baselines used to safely lure, log, and analyze automated botnet and threat-actor behavior in the wild.

## Architecture & Security Control Layer

*   **Network Obfuscation:** The host system's actual administration console is moved to a custom high port, freeing up public port `22` to act as the bait surface.
*   **Kernel Traffic Routing:** Active kernel-level `iptables` rules silently pipe all raw inbound TCP port `22` traffic straight into the honeypot wrapper engine listening on internal port `2222`.
*   **Process Isolation:** The honeypot instance executes entirely inside a low-privilege, isolated system user environment (`cowrie`) utilizing an independent Python virtual container to mitigate remote code execution risks to the root operating system.

## Live Server Status & Deployment Details

This project is actively deployed on a cloud infrastructure node with the following endpoint matrices:

*   **Public Bait Endpoint:** `13.48.42.117:22` (Intercepted by `iptables`)
*   **Internal Honeypot Listener:** `127.0.0.1:2222` (Cowrie Engine Daemon)
*   **Operating System Platform:** Ubuntu LTS / AWS EC2 Instance
*   **Deployment Status:** `ACTIVE` (Process verifying under daemon PID monitoring)

### Runtime Telemetry Matrix
To verify that the live system is actively processing connections, query the internal socket endpoints:
```bash
# Verify the kernel is actively listening and forwarding on port 2222
sudo ss -tulpn | grep 2222

# Check active runtime memory footprint and process verification status
/home/cowrie/cowrie/cowrie-env/bin/cowrie status
Remote Management Protocol
Because Port 22 is explicitly reserved as public bait for threat actors, all legitimate administrative oversight must bypass the iptables NAT translation tables by connecting directly to the high-port SSH daemon configured during your host setup phase.

Repository Directory Blueprint
```
Plaintext
├── etc/
│   ├── cowrie.cfg         # Active honeypot environment settings (fake hostnames, architecture)
│   └── userdb.txt         # Active authentication rule map for brute-force entry logic
├── var/
│   └── log/
│       └── cowrie/
│           ├── cowrie.log # Chronological event engine telemetry
│           └── cowrie.json# Structured JSON playback data tracking attacker commands
└── README.md

````
Production Installation Sequence
1. Provision Base System Requirements
Update systemic build dependencies and set up the target environment wrappers:

Bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git python3-pip python3-venv libssl-dev libffi-dev build-essential iptables-persistent
2. Configure Low-Privilege Runtime User
Bash
sudo adduser --disabled-password cowrie
sudo su - cowrie
3. Deploy Repository & Build Module Context
Clone the application workspace, assemble the Python virtual environment container, and execute the localized project compilation sequence:

Bash
git clone [https://github.com/cowrie/cowrie.git](https://github.com/cowrie/cowrie.git)
cd ~/cowrie
python3 -m venv cowrie-env
source cowrie-env/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
4. Deploy Configuration Parameters
Modern source builds separate working settings from raw asset trees. Populate your local /etc parameters:

Bash
cd ~/cowrie/etc
cp ~/cowrie/src/cowrie/data/etc/cowrie.cfg.dist ./cowrie.cfg
cp ~/cowrie/src/cowrie/data/etc/userdb.example ./userdb.txt
Open userdb.txt and append custom authorization traps to dictate login approval logic:

Plaintext
root:x:admin
root:x:admin123
ubuntu:x:ubuntu
5. Establish Firewall Redirection Matrix
Exit the restricted user context to register the kernel network translation parameters:

Bash
exit
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
sudo netfilter-persistent save
6. Initialize Operational Engine
Re-authenticate to the sandbox space and invoke the daemon framework:

Bash
sudo su - cowrie
cd ~/cowrie && source cowrie-env/bin/activate
/home/cowrie/cowrie/cowrie-env/bin/cowrie start
Threat Analysis & Monitoring Protocols
Monitor active connection vectors, credentials checked, and system interactions in real time:

Bash
tail -f ~/cowrie/var/log/cowrie/cowrie.log
Review comprehensive JSON structures tracking command execution paths and automated weaponization scripts dropped into the sandbox:

Bash
tail -f ~/cowrie/var/log/cowrie/cowrie.json
Disclaimer: This repository is intended strictly for cloud security validation, defensive threat research, and educational analysis applications.
