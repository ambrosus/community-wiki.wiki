### SSH keys (strongly recommended)
If you haven't used SSH keys to login to your node yet, its strongly recommended to add this to your (existing) node.
[Here ](https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/)you can find a tutorial how to do so.

### Disable root logon and change default ports (strongly recommended)
To lower the risk of unauthorized logins to your node you can protect yourself by disabling root password logon. Prerequisite is that you have enabled SSH keys (see above).

More information on how to disable root logon [here](https://support.us.ovhcloud.com/hc/en-us/articles/115001669550-How-to-Secure-Your-SSH-Connection-in-Ubuntu-18-04 ). Beware that if you have firewall rules enabled  you must also enable the new port prior to changing to the new port on the VPS (Hetzner) or on the cloud control panel (DigitalOcean/Vultr).

Example for Hetzner, replace 77 with your new ssh port.
`sudo ufw allow 77/tcp`

### Node strengthen security (2FA) optional
[Install 2FA](https://www.linuxbabe.com/ubuntu/two-factor-authentication-ssh-key-ubuntu-18-04) for your node to access SSH more securely.
