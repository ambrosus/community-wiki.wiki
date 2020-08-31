### Installation guides

There are several providers around that can host your masternode. Here a selection of community guides that help you to go through the process.

* [DigitalOcean](https://medium.com/@delumigreen/the-nontechnical-guide-to-onboarding-an-ambrosus-masternode-a83d98493d3c)

* [Hetzner](https://medium.com/@jerome5/the-nontechnical-guide-to-onboarding-an-ambrosus-masternode-hetzner-edition-60b13ccf4131)

* [Vultr](https://www.reddit.com/r/ambrosus/comments/cmeake/setup_ambrosus_masternode_in_vultrs_vps/ )

* [Vultr Chinese Guide 服务器（VPS）上搭建 Ambrosus 主节点教程]

(https://www.reddit.com/r/ambrosus/comments/cmf1nr/vultr_%E6%9C%8D%E5%8A%A1%E5%99%A8vps%E4%B8%8A%E6%90%AD%E5%BB%BA_ambrosus_%E4%B8%BB%E8%8A%82%E7%82%B9%E6%95%99%E7%A8%8B/ )


### Minimum specs
The minimum specs for all node types are: 
* 2 GB 
* 2 CPUs 
* 40 GB SSD disk

For Atlas nodes it makes sense to choose a VPS provider that allows future expanding of the diskspace (volume) when the 40GB SSD runs out on demand.
Please also note only Ubuntu 18.04 LTS is currently supported. Users trying Ubuntu 20.04 will notice that the install script point to the wrong repository and run unstable.

### Directories and important files
* state.json - this file contains all your node configuration, including private key, do not share this file with anyone.
* output (directory) - contains files that were created during the installation process.
* output/parity_config.toml - Parity config. NB! Please change this file only if you know what you're doing.
* output/docker-compose.yml - Docker Compose config. Each part of Ambrosus Node runs in its own docker container. This file defines what and how will be run.
* output/chain.json - AMB-NET blockchain specification. NB! Please do not change this file.
* output/chains (directory) - Blockchain data.
* output/data (directory) - Mongo DB data.
 
### Firewall
**Hermes & Atlas:**

Port range: 80 Protocol: TCP

Port range: 30303 Protocol: TCP

Port range: 30303 Protocol: UDP

Port range: 22 (SSH)

`sudo ufw default allow outgoing
sudo ufw default deny incoming
sudo ufw allow http/tcp
sudo ufw allow 30303/tcp
sudo ufw allow 30303/udp
sudo ufw allow ssh/tcp
sudo ufw logging on
sudo ufw -f enable
sudo ufw status`

**Apollo:**

Port range: 30303 Protocol: TCP

Port range: 30303 Protocol: UDP

Port range: 22 (SSH)


`sudo ufw default allow outgoing
sudo ufw default deny incoming
sudo ufw allow 30303/tcp
sudo ufw allow 30303/udp
sudo ufw allow ssh/tcp
sudo ufw logging on
sudo ufw -f enable
sudo ufw status`