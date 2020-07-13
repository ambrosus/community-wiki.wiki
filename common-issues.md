### Check listing on explorer
Your node should be listed here, indicating ‘onboarded’. If not reach out to the support team that gave you the whitelisting confirmation.
https://explorer.ambrosus.com/atlas/replacewithyournodeaddress  (for Atlas)
https://explorer.ambrosus.com/apollo/replacewithyournodeaddress  (for Apollo)

For Atlas your node should return onboarded.

![Atlas onboarded](https://img.imageupload.net/2020/07/13/image523d4c1dfd7ed534.png)

For Apollo your node should appear online.

![Offline](https://img.imageupload.net/2020/07/13/image3b62fd8ade529435.png)

![Online apollo](https://img.imageupload.net/2020/07/13/image523d4c1dfd7ed534.png)

### Underpowered node
Running a node requires a VPS that has 2GB RAM, 2VCPU and initially minimum 40GB disk space. Running with less memory can result in out of memory issues and your node will not run correctly.

### Atlas nodeinfo 
Check the nodeinfo page on http://mynodeURL.com/nodeinfo   this should return a json like:

`“commit": " c2ddd4c",`

`"version": "1.1.4",`

`"nodeAddress": "yournodeadress"`

If this site ‘cannot be reached’ appears it could be either firewall related issues or the service is not running. If the site only appears using your IP but not using your domain name (http://replacewithyournodedomainname/nodeinfo , a [DNS issue](https://www.digitalocean.com/community/tutorials/how-to-point-to-digitalocean-nameservers-from-common-domain-registrars)is likely the cause.
