### Migrate VPS provider / Disaster restore
When you just want to move from one VPS instance or VPS provider and keep your node stake/tier use this chapter. This is different than a node stake/tier upgrade as described below. 
The key is **not to retire** the old node! I read on Slack that somebody against advice retired during the switch and lost all its bundles. This is how to proceed:

1) Backup state.json with address + private key from old server locally, for example to your laptop or computer.
The path to this file is:

`cd ambrosus-nop/`

`nano state.json`

2) Shutdown old server (do not destroy / remove the server yet!)

`sudo shutdown -h now`

3) Re-install node on new server. Run setup.sh and follow the instructions to give your node details. When the installer asks you to choose your node address, you need to hit “use existing address” instead of “create a new address”. Add your private key from state.json and complete the setup. Please note: you can skip the transfer of money onto your wallet, and the whitelist approval as that should already be done on the first install. But please don't forget to run the last step from the install guide ->  setup2.sh.

4) If you used an IP to install your Atlas: Change the IP on the new node using the instructions from Node IP change below. Please note this must be done in addition to entering it in the initial setup script!! 
If you used an URL pointing to your domain you only need to update your new node IP in DNS at the domain registar (namecheap for example).

5) Before the node starts working page the blockchain must be in sync, typically takes 4+ hours. See stats page for progress on the sync. Wait until bundles are transferred, see node info page for bundle restore progress (all XX bundles restored).  

6) Destroy / remove old server when the bundle restore process is complete.

### Node URL/IP change Atlas
The following can be used to update your node URL or IP in case of changed domain or IP.

`cd ambrosus-nop/ `

`yarn start`

`change URL (choose from menu arrow keys, enter to confirm)`

`type in the new URL`

`Finish NOP`

This change will be reflected on the Ambrosus Explorer AND your node should appear when entering the URL/IP in your browser under http://node1.domain.com/nodeinfo (or IP http://123.123.123.123/nodeinfo).

### Node retiring Atlas
This chapter explains the node retirement process. Use only if you want to stop running your node, permanently. This process is irreversible and you will loose all your sheltered bundles!

1a.	Verify your node is running on at least version using [the check script](https://github.com/ambrosus/community-wiki/wiki/Self-check).

1b.     Verify if you have at lease 300 AMB on the node balance to cover for bundle transfer fees before starting the retirement procedure.

2.	After the node is updated to the latest version, you can retire and start transfer procedure by running from ambrosus-nop directory:

` cd ambrosus-nop`

 `yarn start`

 `retire (choice from menu) YES<>NO`

 `you will get process started message and can quit NOP`

3.	Now bundles start transferring to available Atlas nodes one by one. You can start NOP from time via ‘yarn start ‘ from to time to check on your retirement process (just repeat step 2 and confirm or cancel the procedure, if necessary). You can monitor the bundle transfer process on your nodeinfo page.

4.	Once the bundles are transferred - the menu will offer to retire your Atlas node. Hit YES and your node gets deactivated.

5.	Shutdown your node.

`cd ./output`

`docker-compose down` 

6.	At this point your masternode is retired, as will be displayed on the Ambrosus Explorer. Also your masternode stake will be released to your AMB native wallet. You can destroy your VPS instance if you no longer require it.

### Node stake upgrade/downgrade (Atlas)
You can use the same VPS instance and even the same URL if you want to upgrade your Atlas node. Example upgrade paths:
* Sigma -> Omega
* Zeta -> Sigma
* Zeta -> Omega (you can go straight for Omega, you can skip Sigma).

Please keep in mind that if you want to upgrade it involves retiring your existing node first. Meaning your collected bundles on your current node tier will be transferred to other active nodes and you will have to start collecting new bundles from scratch all over again on the higher tier!

Step 1. Backup your state.json file from ambrosus-nop folder. For example copy it locally to your laptop. 

Step 2. Retire your node, see chapter Node Retiring for more info. 

Step 3. Inform techsupport (support@ambrosus.io) in order to remove your node from whitelist. Do not continue with the next step until node is fully retired and you have received confirmation your node has been delisted.

Step 5. Top up or lower additional balance in native AMB required for your node tier to your wallet address (using MetaMask wallet, or send from an Exchange, but make sure to send native AMB). 

Step 6. Rerun `setup.sh`

Step 7. Use existing address that you have saved in your state.json in step 1.

Step 8. Wait until you have confirmation about your onboarding/whitelisting -> run `setup2.sh`


### Node check stored bundles Atlas
The easiest way to see your bundle count is to check the [explorer](https://explorer.ambrosus.io/atlas).

Alternatively, this command will tell you the stored number of bundles on your node.

`docker exec -it mongod mongo ambrosus --eval "db.bundle_metadata.find({'repository.status': 'SHELTERED'}).count()"`

MongoDB shell version v4.0.10
connecting to: mongodb://127.0.0.1:27017/ambrosus?gssapiServiceName=mongodb

Implicit session: session { "id" : UUID("e9cd6bc2-e516-4fe8-991f-2d3d0873adc7") }

MongoDB server version: 4.0.10

 **9** -> This is the number of bundles you are currently sheltering.

To see a list of bundles use:
`docker exec -it mongod mongo ambrosus --eval "db.bundle_metadata.find({'repository.status': 'SHELTERED'}).sort( {holdUntil: 1 } ) "`

### Old docker images cleanup
The following can be used cleanup unused docker resources.

`cd ambrosus-nop/output/`

`docker system prune -a`

### Old docker logs cleanup
The following can be used cleanup unused docker resources.

`truncate -s 0 /var/lib/docker/containers/*/*-json.log`

