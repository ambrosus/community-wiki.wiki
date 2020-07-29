### Node payouts Atlas
![Reward structure](https://img.imageupload.net/2020/07/13/image8389101ee4937c52.png)
_Graphic Credits to Captain Crypto. An updated version to the latest Cryptonomics 2.0 will follow._

Atlas rewards are cumulative over time, this picture explains that well
![Cumulative rewards explained](https://img.imageupload.net/2020/07/13/imagef9f6b59c4af1687c.png)
_Graphic Credits to Captain Crypto. An updated version to the latest Cryptonomics 2.0 will follow._

### Node payouts Atlas
Your node will gather rewards for sheltering, once a month these figures are updated, the next payout date indicates when exactly. On the explorer you can also view the available payout balance, the forecast and your current balance. 

![Available payout](https://img.imageupload.net/2020/07/13/image776c6abe1b186a50.png)

To add the available payout to your node balance you need to launch the payout process. To withdraw your rewards run:

`cd ambrosus-nop/ `

`yarn start`

`payouts (choose from menu arrow keys, enter to confirm)`

After the payout function has been run the node balance increases with the available payout amount. You can now transfer or sell this amount (native AMB). Remember though that a minimum of 50 AMB a month is required to cover for gas fees, so don't empty the balance completely or your node will stop working.

Please note, Apollo rewards are added instantly to your balance so there is no payout function for Apollo!

### Node rewards
You can enter your node address onto [https://amb.money/](https://amb.money/) under 'my nodes' to monitor the number of block mined (Apollo) or the number of bundles sheltered last 24 hours (Atlas) and also the payouts available.

![Statistics](https://img.imageupload.net/2020/07/24/image1d49e88a9f770ff8.png)

### Apollo Reward tracking
There is a community tool for daily reward tracking on Apollo's with a Python script. Check it out here:
https://github.com/inlak16/AMB-NET-TouchBar-Dashboard/wiki/Track-daily-Apollo-rewards