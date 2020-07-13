### Node software update automatically
The node software from March 2020 onwards includes an auto-update feature that runs overnight. There is no need to run this update command on a regular base as this is already scheduled as cron-task (recurring background task), provided you have updated once manually since March 2020.

### Node software update semi-automatic
To check for an outdated node software semi-automatically, Use automated troubleshoot / check script. This script checks among other things for outdated node software and will update automatically to the latest version if required.

### Node software update manually
If you still want to upgrade manually use: 

`cd /ambrosus-nop/ `

`sudo ./update.sh `

At the moment there is no way to verify if you have the latest version other then running the check script. 
 
