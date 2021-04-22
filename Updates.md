### Node software update automatically
The node software from March 2020 onwards includes an auto-update feature that runs overnight. There is no need to run this update command on a regular base as this is already scheduled as cron-task (recurring background task), provided you have updated once manually since March 2020 and you have run the check.sh script once after 18th of September. See [this topic](https://github.com/ambrosus/community-wiki/wiki/common-issues#node-update-error) for more info about common update issues.

### Node software update manually
If you still want to upgrade manually use: 

`cd /ambrosus-nop/ `

`sudo ./update.sh `

### Current latest version
* Ambrosus Node 1.1.12 (Atlas and Hermes)
* MongoDB 4.2.9 (Atlas and Hermes)
* Parity 2.7.2 (Altas, Hermes and Apollo)

You can verify this by running the following command on your node:
`docker container ls` 
 
### Node system update (OS) manually
This is the equivalent of Windows Update but then for Linux (Ubuntu example). You should update your node on a regular basis. Don’t forget to have a good backup strategy in place. This command updates your system.

`sudo apt-get update && sudo apt-get upgrade -y `

This command is basically the same, but automatically reboots the server afterwards 

`sudo apt-get update && sudo apt-get upgrade -y && sudo reboot`    

One step further you could go by updating the whole OS, incl. dist upgrades, clear unused packages and reboot afterwards.

`sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get dist-upgrade -y && sudo apt-get autoremove -y && sudo reboot`

### Node system update (OS) automatic
Optionally: you can automate the OS system update process for security updates:

https://www.cyberciti.biz/faq/ubuntu-enable-setup-automatic-unattended-security-updates/

### Various software
The software installer package is not installed via apt software manager. In order to manually update this software run: 
 
`sudo npm install -g npm`

`sudo npm install -g yarn`

Only required when the dependency raises your yarn version being out of date.
