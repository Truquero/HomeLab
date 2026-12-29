# Setup Defender

The Defender runs **Wazuh** to collect, analyze and visualize the logs sent by the Victim.

The Defender hosts the three central Wazuh components: the indexer, the server and the dashboard. To install all of them, run the following command:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

When the installation finishes, the installer prints the admin credentials for the dashboard. Save them.

To find the Defender's IP address, run:

```bash
ip a
```

Then open a browser and go to the following URL, replacing `IP_DEFENDER` with that address, and log in:

```
https://IP_DEFENDER
```

The dashboard uses a self-signed certificate, so the browser will show a security warning the first time. Accept it to continue.

![Wazuh dashboard](img/setup-defender-01.png)

Next step: [Setup Victim](03-setup-victim.md).
