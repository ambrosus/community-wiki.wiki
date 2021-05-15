### Network statistics
First off you can use the [[Network Statistics|Network statistics]] to see if your node is healthy.

### Node statistics 
You can enter your node address onto [https://amb.money/](https://amb.money/) under 'my nodes' to monitor the number of block mined (Apollo) or the number of bundles sheltered last 24 hours (Atlas).

![Statistics](https://github.com/ambrosus/community-wiki/blob/master/ambmoney.png)

### Nodeinfo  
Current status of the Node can be viewed at /nodeinfo URL (if you hold an Atlas or Hermes), for example http://my-cool-amb-node.com/nodeinfo or http://91.52.225.135/nodeinfo if you used an IP based setup. This is the primary source of information. If the page fails to open or returns some error - the node is not operating properly, it could be either firewall related issues or the service is not running. If the site only appears using your IP but not using your domain name (http://replacewithyournodedomainname/nodeinfo , a [DNS issue](https://www.digitalocean.com/community/tutorials/how-to-point-to-digitalocean-nameservers-from-common-domain-registrars) is likely the cause.

 Example /nodeinfo output:

 `"commit": "995579b",
  "version": "1.1.4",
  "nodeAddress": "0x4b8987bAb7d87bAb7d4b898aa0e7587bAb7d8aa0",
  "mode": "normal",

      "timestamp": "2019-09-10T11:52:22.734Z",
      "message": "Bundle fetched",
      "blockNumber": 2399834,
      "logIndex": 0,
      "transferId": "0x9048cfae83b83bea6a7cf9bf9956237cf9ea6a7cf9bf9956237cf9380d0ac41c",
      "donorId": "0x87bAb7d4b89887bAb7d87bA98aa0e7587bAb7d81",
      "bundleId": "0x85f430add511074c7a1cb341eadbc5dfdb123f9956237cf9feaa610f894cbd42",
      "count": 1
    ,
    "more messages.."
 

* commit - git commit hash of Ambrosus Node software
* version - Ambrosus Node version
* workerLogs - latest log messages. Please note, errors in this log don't necessarily mean that something is wrong with your node. See [[Common issues|common issues]].

### Get automatic telegram notifications for things happening on your node(s) and on AMB-net

There is a community created script for periodic execution on one node that notifies you on the following changes:
Node(s) going offline, coming back online, Atlas node(s) having less than 10 AMB of balance left for challenge transactions, Daily-Bundles rise to any "barrier" that you set as notification, a daily overview of all your nodes in combination with network stats and Hermes updates like shown below. Optionally you can run a seperate little script on each node to get warnings, when disk-space is getting low.
Here's the installation guide: https://github.com/inlak16/AMB-NET-TouchBar-Dashboard/wiki/Getting-updates-from-your-node(s)-through-telegram

<img src="https://github.com/inlak16/AMB-NET-TouchBar-Dashboard/blob/master/tutorial-images/telegram_notification_daily_overview3.jpg" width="500">
<img src="https://github.com/inlak16/AMB-NET-TouchBar-Dashboard/blob/master/tutorial-images/telegram_notification_bundle_rise.jpg" width="500">
<img src="https://github.com/inlak16/AMB-NET-TouchBar-Dashboard/blob/master/tutorial-images/telegram_notification_low_disk_space_.jpg" width="500">


### Generic monitoring
Providers like DO and Hetzner provide agents or cloud tools that allow you to monitor node performance KPI from the cloud control page.

![Monitoring](https://docs.digitalocean.com/images/droplets/pages/graphs.346f1e89087b95013bbd1a3f395b11ef3729573f3526eda1ade3ad764c1c2b38.png)
 
See here for more info
[DO monitoring](https://www.digitalocean.com/docs/droplets/how-to/graphs/ )

There are plenty of cloud providers who offer basic uptime checking, like https://www.site24x7.com/free-server-monitoring.html which allow up to 5 servers to monitor for free.

### CPU, MEM, Processes
Another free to use tool is HTOP which also gives you some good indication of your nodes health

![htop](https://i.ytimg.com/vi/Qw2ZUf0hTF8/maxresdefault.jpg)

### Disk space
Use ‘df -h’ to check available diskspace

![Diskspace](https://lcom.static.linuxfound.org/sites/lcom/files/diskspace_1.jpg)

### AMB-NET-TouchBar-Dashboard for Mac

A Macbook TouchBar Dashboard created for easily monitoring and controlling your ATLAS or APOLLO Node(s) on AMB-Net through BetterTouchTool

https://github.com/inlak16/AMB-NET-TouchBar-Dashboard/

<img src="https://github.com/inlak16/AMB-NET-Touchbar-Dashboard/blob/master/tutorial-images/Node_Info_Touchbar_2.jpg" width="500">

<img src="https://github.com/inlak16/AMB-NET-Touchbar-Dashboard/blob/master/tutorial-images/Node_Control_Touchbar_sm_.jpg" width="500">


