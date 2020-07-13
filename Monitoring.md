### Network statistics
First off you can use the [[Network Statistics|Network statistics]] to see if your node is healthy.

### Nodeinfo (Atlas only)

Check nodeinfo (Atlas only)
Check the nodeinfo page on http://mynodeURL.com/nodeinfo   this should return a json like:

`“commit": " c2ddd4c",`

`"version": "1.1.4",`

`"nodeAddress": "yournodeadress"`


### Generic monitoring
Providers like DO provide agents that allow you to monitor node performance KPI.

![Monitoring](https://img.imageupload.net/2020/07/13/image0896dc9a230a1089.png)
 
See here for more info
[DO monitoring](https://www.digitalocean.com/docs/droplets/how-to/graphs/ )

There are plenty of cloud providers who offer basic uptime checking, like https://www.site24x7.com/free-server-monitoring.html which allow up to 5 servers to monitor for free.

### CPU, MEM, Processes
Another free to use tool is HTOP which also gives you some good indication of your nodes health

![htop](https://img.imageupload.net/2020/07/13/image1ad84cd8ac9fe97a.png)

### Disk space
Use ‘df -h’ to check available diskspace

![Diskspace](https://img.imageupload.net/2020/07/13/image86b0ffd918801a35.png)

### Node cache cleanup
The following can be used cleanup unused docker resources.

`cd ambrosus-nop/output/`

`docker system prune -a`

![cleanup](https://img.imageupload.net/2020/07/13/image2d5273fe8b66b415.png)

### AMB-NET-TouchBar-Dashboard for Mac

A Macbook TouchBar Dashboard created for easily monitoring and controlling your ATLAS or APOLLO Node(s) on AMB-Net through BetterTouchTool

https://github.com/inlak16/AMB-NET-TouchBar-Dashboard/tree/master/Code-Snippets

![Mac1](https://img.imageupload.net/2020/07/13/imagec5d135a8cceede96.png)

![Mac2](https://img.imageupload.net/2020/07/13/image9779c5f7bdb290de.png)

