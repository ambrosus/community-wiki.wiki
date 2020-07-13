A script has been provided by the tech team to automatically check for common issues and advise about the state of your node. You must [[Update|Updates]] your node manually to latest version in order to be able to use this feature.  

`cd ~`

`source <(sudo curl -s https://nop.ambrosus.com/check.sh)`

The results should look like this:

![Check](https://img.imageupload.net/2020/07/13/image9f2b36f73766df24.png)

Common issues in check sh:

* If URL in state.json is not the same as contract is thrown then the check will throw “URLs in state.json and contract mismatch” Follow the instructions from [https://github.com/ambrosus/community-wiki/wiki/Maintenance-Atlas#node-urlip-change-atlas](Node url change) to correct the URL.  Also if you have used https:// in your URL for the node the check script will detect your version, as it currently only runs on http:// 

* If an rpcall error is thrown that means usually that docker is not running. Have you completed the setup with `setup2.sh`?

* If 'URL: nodeinfo check failed' that means the nodeinfo page for Atlas is not runnning (yet). When you have just installed your node this requires the blockchain to be in sync prior before this page gets displayed. This can take up to 4-5 hours easily. 
