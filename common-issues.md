### Check listing on explorer
Your node should be listed here, indicating ‘onboarded’. If not reach out to the support team that gave you the whitelisting confirmation.
https://explorer.ambrosus.com/atlas/replacewithyournodeaddress  (for Atlas)
https://explorer.ambrosus.com/apollo/replacewithyournodeaddress  (for Apollo)

For Atlas your node should return onboarded.

![Atlas onboarded](https://img.imageupload.net/2020/07/13/image523d4c1dfd7ed534.png)

For Apollo your node should appear online and give the uptime. In case offline is shown there is likely something wrong with your node.

![Offline](https://img.imageupload.net/2020/07/13/image3b62fd8ade529435.png)

### Underpowered node
Running a node requires a VPS that has 2GB RAM, 2VCPU and initially minimum 40GB disk space. Running with less memory can result in out of memory issues and your node will not run correctly.

### Atlas nodeinfo 
Check the nodeinfo page on http://mynodeURL.com/nodeinfo   this should return a json like:

`“commit": " c2ddd4c",`

`"version": "1.1.4",`

`"nodeAddress": "yournodeadress"`

If this site ‘cannot be reached’ appears it could be either firewall related issues or the service is not running. If the site only appears using your IP but not using your domain name (http://replacewithyournodedomainname/nodeinfo , a [DNS issue](https://www.digitalocean.com/community/tutorials/how-to-point-to-digitalocean-nameservers-from-common-domain-registrars)is likely the cause.

### Firewall issues
The following ports should be configured in your firewall (For all ports add the source 0.0.0.0/0.)
For Atlas/Hermes these should be open:
* 	Port range: 80 Protocol: TCP
* 	Port range: 30303 Protocol: TCP
* 	Port range: 30303 Protocol: UDP
* 	Port range: 22 Protocol: TCP (for Putty/SSH)

For Apollo:
* 	Port range: 30303 Protocol: TCP
* 	Port range: 30303 Protocol: UDP
* 	Port range: 22 Protocol: TCP (for Putty/SSH)

### Docker not running
Use 'docker container ls' from output directory (ambrosus-nop/output)
For Atlas you should see the following 5 containers up and running!   

![Docker containers](https://img.imageupload.net/2020/07/13/image07ea8cca35c9ec4a.png)

For Apollo you should see only 2 containers up and running!

![apollo](https://img.imageupload.net/2020/07/13/imagea6129b9ccf5a7ff5.png)

If you don’t see the containers running (up status in image status) run 
`‘docker-compose up -d’ from output directory (cd ambrosus-nop/output/)`

[![imagea6129b9ccf5a7ff5.png](https://img.imageupload.net/2020/07/13/imagea6129b9ccf5a7ff5.png)](https://www.imageupload.net/image/1zwRM)