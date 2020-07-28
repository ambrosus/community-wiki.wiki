### Node payouts Atlas
Your node will gather rewards for sheltering, once a month these figures are updated, the next payout date indicates when exactly. On the explorer you can also view the available payout balance, the forecast and your current balance. 

![Available payout](https://img.imageupload.net/2020/07/13/image776c6abe1b186a50.png)

To add the available payout to your node balance you need to launch the payout process. To withdraw your rewards run:

`cd ambrosus-nop/ `

`yarn start`

`payouts (choose from menu arrow keys, enter to confirm)`

After the payout function has been run the node balance increases with the available payout amount. You can now transfer or sell this amount (native AMB). Remember though that a minimum of 50 AMB a month is required to cover for gas fees, so don't empty the balance completely or your node will stop working.

Please note, Apollo rewards are added instantly to your balance so there is no payout function for Apollo!

### Migrate VPS provider / Disaster restore
When you just want to move from one VPS instance and keep your node stake/tier use this chapter. This different than a node stake/tier upgrade as described below. 
The key is **not to retire** the old node! I read on Slack that somebody against advice retired during the switch and lost all its bundles. This is how to proceed:

1) backup state.json with address + private key from old server locally, for example to your laptop or computer.
The path to this file is 

`cd ambrosus-nop/`

`nano state.json`

2) shutdown old server

3) re-install node on new server. Run setup.sh and follow the instructions to give your node details. When the installer asks you to choose your node address, you need to hit “use existing address” instead of “create a new address”. Add your private key from state.json and complete the setup.

4) If you used an IP to install your Atlas: Change the IP on the new node using the instructions from Node IP change below. If you used an URL you only need to update your new node IP in DNS at the domain registar (namecheap for example).

5) Before the node starts working page the blockchain must be in sync, typically takes 4+ hours.  Wait until bundles are transferred, see node info page for progress (all XX bundles restored).  

6) Destroy / remove old server when the bundle transfer process is completed.

### Node URL/IP change Atlas
The following can be used to update your node URL or IP in case of changed domain or IP.

`cd ambrosus-nop/ `

`yarn start`

`change URL (choose from menu arrow keys, enter to confirm)`

`type in the new URL`

`Finish NOP`

This change will be reflected on the amb-explorer AND your node should appear when entering the URL/IP in your browser under http://node1.domain.com/nodeinfo (or IP http://123.123.123.123/nodeinfo).

### Node retiring Atlas
This chapter explains the node retirement process. Use only if you want to stop running your node, permanently. This process is irreversible and you will loose all your sheltered bundles!

1.	Verify your node is running on at least version using the check script.

2.	After the nodes is updated to the latest version, you can retire and start transfer procedure by running from ambrosus-nop directory

` cd ambrosus-nop`

 `yarn start`

 `retire (choice from menu) YES<>NO`

 `you will get process started message and can quit NOP`

3.	Now bundles start transferring to available Atlas nodes one by one. You can start NOP from time via ‘yarn start ‘ from to time to check on your retirement process (just repeat step 2 and confirm or cancel the procedure, if necessary).

4.	Once the bundles are transferred - the menu will offer to retire your Atlas node. Hit YES and your node gets deactivated.

5.	Shutdown your node

`cd ./output`

`docker-compose down` 

6.	At this point your masternode is retired, as will be displayed on the Ambrosus explorer. Also your masternode stake will be released to your AMB native wallet. You can destroy your VPS instance if you no longer require it.

### Node stake upgrade/downgrade (Atlas)
You can use the same VPS instance and even the same URL if you want to upgrade your Atlas node. Example upgrade paths:
* Sigma -> Omega
* Zeta -> Sigma
* Zeta -> Omega (you can go straight for Omega, you can skip Sigma).

Please keep in mind that if you want to upgrade it involves retiring your existing node first. Meaning your collected bundles on your current node tier will be transferred to other active nodes and you will have to start collecting new bundles from scratch all over again on the higher tier!

Step 1. Backup your state.json file from ambrosus-nop folder. For example copy it locally to your laptop. 

Step 2. Retire your node, see chapter Node Retiring for more info. 

Step 3. Inform techsupport (tech@ambrosus.com) in order to remove your node from whitelist. Do not continue with the next step until node is fully retired and you have received confirmation your node has been delisted.

Step 5. Top up or lower additional balance required for your node tier to your wallet address (using the bridge, or native AMB same as the initial onboarding). 

Step 6. Rerun `setup.sh`

Step 7. Use existing address that you have saved in your state.json in step 1.

Step 8. Wait until you have confirmation about your onboarding/whitelisting -> run `setup2.sh`


### Node check stored bundles Atlas
This command will tell you the stored number of bundles on your node.

`docker exec -it mongod mongo ambrosus --eval "db.bundle_metadata.find({'repository.status': 'SHELTERED'}).count()"`

MongoDB shell version v4.0.10
connecting to: mongodb://127.0.0.1:27017/ambrosus?gssapiServiceName=mongodb

Implicit session: session { "id" : UUID("e9cd6bc2-e516-4fe8-991f-2d3d0873adc7") }

MongoDB server version: 4.0.10

 **9** -> This is the number of bundles you are currently sheltering.

To see a list of bundles use:
docker exec -it mongod mongo ambrosus --eval "db.bundle_metadata.find({'repository.status': 'SHELTERED'}).sort( {holdUntil: 1 } ) "

### Node cache cleanup
The following can be used cleanup unused docker resources.

`cd ambrosus-nop/output/`

`docker system prune -a`

![cleanup](https://img.imageupload.net/2020/07/13/image2d5273fe8b66b415.png)

