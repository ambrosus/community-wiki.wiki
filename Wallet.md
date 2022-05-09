### Hardware Wallets
With MetaMask you can connect a hardware wallet such as a Ledger device to store, send and receive native AMB. Instructions can be found [here](https://blog.ambrosus.io/setting-up-ledger-hardware-wallet-to-store-amb-a-step-by-step-guide-20731d8273fe) for Mac and Windows.   

### Software Wallets
Currently there are two supported software wallets for native AMB being MetaMask and [Trustee Wallet](https://ambrosus.io/wallet).
See more information below.

### Native AMB in Trustee Wallet
![Adding](https://pbs.twimg.com/media/E61PYnbXEAA_gBM?format=jpg&name=small)

![Sending](https://pbs.twimg.com/media/E61PtysXIAI8eI9?format=jpg&name=small)

![Receiving](https://pbs.twimg.com/media/E61PkagWUAAPT3f?format=jpg&name=small)

### ERC-20 in MetaMask
To see your ERC-20 Amber in MetaMask follow the steps. Open MetaMask, click on tokens tab and then click on “Add token”.
Please note that the network swapped to Native AMB and ERC-20 coins should be swapped in order to use them on nodes for example.
Enter following data:
* Token contract address: 0x4dc3643dbc642b72c158e7f3d2ff232df61cb6ce
* Token symbol: AMB
* Decimals of precision: 18
Click “Add” and you will be able to see your ERC-20 Amber.
![ERC20 Token](https://github.com/ambrosus/community-wiki/blob/master/network.png)

### Native AMB in MetaMask Main-Net
To connect to the Ambrosus Main Network, you will need to enter the Ambrosus RPC URL for the different networks that can be accessed:
Main-Net: https://network.ambrosus.io

More concretely, you do this by selecting the ‘Networks’ tab in the top right corner and then clicking on “Custom RPC” the last option available.
Once you have done this, you simply copy paste the network URL into the area entitled “New RPC URL”, pick a name, set the token name to AMB, and set the chainID to “0x414e” then press save. This connects your MetaMask wallet with the Ambrosus Main-Network. Note, after saving the ChainID may show 16718 this is normal.

![](https://github.com/ambrosus/community-wiki/blob/master/network.png)

### Native AMB in MetaMask Test-Net
Same as the Main-Net instructions above instead use this URL https://network.ambrosus-test.io and this ChainID 0x5614.

### MetaMask update 9.5 issue
Since MetaMask 9.5 an issue surfaced with transferring AMB. MM Team has provided a fix and you should use version 9.5.2 or higher.