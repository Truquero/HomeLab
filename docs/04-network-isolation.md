# Network Isolation

Shut down the 3 virtual machines. For each one, open its settings in **Oracle VirtualBox**.

![VirtualBox machine settings](img/setup-virtual-machine-01.png)

In the settings window, switch to expert mode and open the **Network** tab. Disable the NAT adapter and enable another adapter attached to **Host-Only Adapter**.

![Disable the NAT adapter](img/setup-virtual-machine-02.png)
![Enable the Host-Only adapter](img/setup-virtual-machine-03.png)

## Network layout

Once these steps are complete, the network looks like this:

![Network topology](img/network_topology.png)

The three machines are completely isolated from the internet, and their only connection to the outside is through my PC.

The machines can reach each other, but each one has a single role:
- The **Attacker** only attacks the Victim.
- The **Victim** sends its logs to the Defender.
- The **Defender** detects the attack and responds to it.
