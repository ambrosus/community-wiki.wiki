### Migrate VPS provider / Disaster recovery Apollo
When you just want to move from one VPS instance or VPS provider and keep your node stake/tier use this chapter. This is different than a node stake upgrade as described below. The key is not to retire the old node!

For changing server:
1) Backup state.json with address + private key from old server locally, for example to your laptop or computer.
The path to this file is 

`cd ambrosus-nop/`

`nano state.json`

2) Shutdown old server (do not destroy the old server yet!)

`sudo shutdown -h now`

3) Re-install node on new server. Run setup.sh and follow the instructions to give your node details. When the installer asks you to choose your node address, you need to hit “use existing address” instead of “create a new address”. Add your private key from state.json and complete the setup. Please note: you can skip the token swap (bridge) part, the transfer of money onto your wallet, and the whitelist approval as that should already be done on the first install. But please don't forget to run the last step from the install guide ->  setup2.sh.


4) Before the node starts working page the blockchain must be in sync, typically takes 4+ hours. See stats page for sync progress. Your Apollo will be working right after the blockchain sync which can be verified if the balance is increasing and you see blockrewards on the explorer.

5) Destroy / remove old server when the node is increasing balance and getting block rewards on the explorer.

### Node retire Apollo
You can retire by running from ambrosus-nop directory

` cd ambrosus-nop`

 `yarn start`

 `retire (choice from menu) YES<>NO`


Apollo retire is instantly, staked funds are directly available to your wallet. After retiring the Apollo spot will remain yours during 1 month after retirement. If the node stays retired for longer - it will get removed from the validators list. If it’s a reserved spot and the node gets retired to increase its stake and come back - such node’s minimum stake remains the same as before and can be increased by as much as the node holder desires.

### Node stake change Apollo
Increasing the stake of an Apollo involves retiring and staking again with a higher balance. There is no need for re-whitelisting as long as the new stake is higher than the whitelisted one. If its lower – then you need to re-whitelist your Apollo for the new stake.
 
Step 1: Backup your state.json file from ambrosus-nop folder. For example copy it locally to client. 

Step 2: Retire your node:

`cd ~/ambrosus-nop/output`

`yarn start`

select `retire` then `finish nop`

Step 3: Add additional native AMB balance to wallet address (for example using the bridge, same as the initial onboarding or transfer from Exchange with native AMB). 

Step 4: Start the setup again:

`cd ~/ambrosus-nop/output`

`yarn start`

`type in your higher/lower stake next to the displayed minimum stake required` 

`confirm`

### Node cache cleanup
The following can be used cleanup unused docker resources.

`cd ambrosus-nop/output/`

`docker system prune -a`

![cleanup](https://img.imageupload.net/2020/07/13/image2d5273fe8b66b415.png)

### Inactive Apollo elimination
Take care of your node and make sure its running consistently. If yours goes offline for 30 consecutive days the node will be automatically eliminated.
You have 30 days after retirement to onboard again with your stake, else you will loose that spot. So to summarize you have 30 days to retirement then 30 days until whitelisting is removed. This is especially important for those who have 250k Apollo spots which you will not get back as the stake is nowadays 1 million AMB!

Q: What is the timeframe for elemination (days/weeks/months?) 

A: The timeframe for elimination is 30 days of being offline.

Q: What is the course of action, automatic retire by Ambrosus ? 

A: The course of action is automatic retirement by script.

Q: Return stake to node holder in that case automatically too?  

A: Returning the stake to holder's wallet

Q: Is there a advance warning to the node holder prior to elimination etc.

A: No warning. It is a node operators duty to actively keep his node running and updated, and to observe the 30 days of inactivity. Ambrosus-Network requires active workers—thats the ambrosus tokenomics





