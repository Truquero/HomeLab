# HomeLab
This repository is a journal of the vulnerabilities I study in a controlled environment.

The lab runs on my main computer, which hosts three virtual machines: an attacker, a victim and a defender. The machines are isolated from the internet and are only connected briefly to install the required packages.

The following diagram shows the network topology used in every scenario.

![Network topology](docs/img/network_topology.png)

### Lab setup
Follow these guides in order to build the lab:

1. [Setup Virtual Machines](docs/01-setup-virtual-machines.md)
2. [Setup Defender](docs/02-setup-defender.md)
3. [Setup Victim](docs/03-setup-victim.md)
4. [Network Isolation](docs/04-network-isolation.md)

### Versions
| Component | Version |
| :--- | :--- |
| Oracle VirtualBox | — |
| Ubuntu Server (Defender and Victim) | 26.04 LTS |
| Kali Linux (Attacker) | 2026.3 |
| Wazuh | 4.14 |

### Scenarios
| ID | Description | Status |
| :--- | :--- | :--- |
| [01](scenarios/01-ssh-brute-force/) | SSH brute force detection and mitigation | In progress |
