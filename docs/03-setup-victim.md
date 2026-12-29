# Setup Victim

The Victim needs a Wazuh agent to collect its logs and send them to the Defender.

In the Wazuh dashboard hosted on the Defender, go to **Home > Overview** and deploy a new agent.

Fill in the required fields, then copy the generated command and run it on the Victim machine.

When the installation finishes, check that the agent appears as active in the dashboard.

![Active agent in the Wazuh dashboard](img/setup-victim-01.png)

Next step: [Network Isolation](04-network-isolation.md).
