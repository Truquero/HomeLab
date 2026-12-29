# Setup Virtual Machines

The lab uses **3 virtual machines**:
- **Attacker:** Kali Linux
- **Defender:** Ubuntu Server
- **Victim:** Ubuntu Server

The machines are virtualized with **Oracle VirtualBox**.

Download the images from the following links:
- [Ubuntu Server](https://ubuntu.com/download/server/thank-you?version=26.04.1&architecture=amd64&lts=true)
- [Kali Linux](https://cdimage.kali.org/kali-2026.3/kali-linux-2026.3-installer-amd64.iso)

Configure each machine as you prefer (RAM, CPU cores, disk, username, password, etc.) and start it. Keep in mind that the Defender runs the full Wazuh stack, so it needs more resources than the other two machines (at least 4 GB of RAM).

Once you have access to the terminal, run the following commands on every machine:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y net-tools openssh-server
```

`net-tools` provides commands such as `ifconfig`, and `openssh-server` installs the SSH service. Start the SSH service and enable it on boot:

```bash
sudo systemctl enable --now ssh
```

Before isolating the machines from the internet, complete the [Setup Defender](02-setup-defender.md) and [Setup Victim](03-setup-victim.md) guides, since both need to download Wazuh.
