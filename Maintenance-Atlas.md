### Node URL/IP change Atlas
The following can be used to update your node URL or IP in case of changed domain or IP.

`cd ambrosus-nop/ `

`yarn start`

`change URL (choose from menu arrow keys, enter to confirm)`

`type in the new URL`

`Finish NOP`

This change will be reflected on the amb-explorer AND your node should appear when entering the URL/IP in your browser under http://node1.domain.com/nodeinfo (or IP http://123.123.123.123/nodeinfo).

### Node retiring Atlas
This chapter explains the node retirement process. Use only if you want to stop running your node, permanently. This process is irreversible and you will loose all your sheltered bundes!

1.	Verify your node is running on at least version 1.1.1 commit #995579b.  You can verify by going to http://yournodeip/nodeinfo If this page returns a lower number or different commit #, you need to update your node to the latest version first. See chapter node software update. 

2.	After the nodes is updated to version 1.1.1, you can retire and start transfer procedure by running from ambrosus-nop directory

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
