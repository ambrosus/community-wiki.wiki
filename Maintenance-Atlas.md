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

`docker-compose down -d`

6.	At this point your masternode is retired, as will be displayed on the Ambrosus explorer. Also your masternode stake will be released to your AMB native wallet. You can destroy your VPS instance if you no longer require it.

### Node tier/stake upgrade (Atlas)
You can use the same VPS instance and even the same URL if you want to upgrade your Atlas node. Example upgrade paths:
Sigma -> Omega
Zeta -> Sigma
Zeta -> Omega (you can go straight for Omega, you can skip Sigma).

Please keep in mind that if you want to set up a new node, your old bundles will be transferred to other active nodes and you will have to start collecting new bundles all over again!

Step 1. Backup your state.json file from ambrosus-nop folder. For example copy it locally to your laptop. 
You need state.json in case you want to run the same node with the same wallet address. 
 
Step 2. Retire your node, see chapter Node Retiring for more info. 

Step 3. Inform techsupport in order to remove your node from whitelist. Do not continue with the next step until node is fully retired and you have received confirmation your node has been delisted.

Step 5. Top up additional balance required for your node tier to your wallet address (using the bridge, same as the initial onboarding). 

Step 6. Rerun setup.sh
Step 7. Use existing address that you have saved in your state.json in step1.

Step 8. Wait until you have confirmation about your onboarding/whitelisting -> run setup2.sh
https://www.reddit.com/r/ambrosus/comments/deh8ow/how_to_retire_upgrade_your_atlas_node  
Credits to RabiedRooster for some steps in this Guide!

