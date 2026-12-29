# 01 - SSH Brute Force

The Attacker launches an SSH brute force attack against the Victim. The Defender uses the Victim's logs to detect the attack, and the Victim is then hardened by blocking any IP that fails to log in *X* times.

## Initial configuration

Before starting, set up the machines following the [setup guides](../../README.md#lab-setup).

The Victim must have the SSH server running. To check it, run:

```bash
systemctl status ssh
```

If the command returns an error, temporarily reconnect the machine to the internet and install the package:

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

The Attacker only needs the SSH client, which Kali Linux includes by default.
