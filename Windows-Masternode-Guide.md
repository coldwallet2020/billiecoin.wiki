![](https://billiecoin.org/wiki/pmn1.png)

***
# Setup Version 1.1.1
Tested on Windows 7

Setting up a Masternode on a Windows system at home is more complicated than renting a VPS, you will need more technical skills than the average user here.

## BEFORE YOU BEGIN, YOU WILL NEED:
* 25,000 Billiecoins (BILCO)
* The latest Billiecoin wallet, which can always be found here [https://github.com/coldwallet2020/billiecoin/releases](https://github.com/coldwallet2020/billiecoin/releases)
* A computer with Windows 7, 8 or 10
* A Windows Command Prompt
* An ability to follow instructions to the letter!!!

**BE AWARE:** The only way you can set a Masternode on Windows is when your network interface have a Static External IP (If you ISP Change you IP from time to time this will not work). This is because of the way the Masternode checks itself to see if it is capable of. To put it in layman's terms: you have to actually put a LAN cable coming from your ISP into your network card. If you complete the installation with IP e.g. 62.156.167.10 and a week later your ISP assign you another one e.g. 62.156.111.33 then you will stop receiving rewards.

**If you don't know your IPV4 just go to [http://whatismyip.host/](http://whatismyip.host/)**

**ALSO NOTE:** You must have **Port 5369 Open**! If you don't know how to do this, Google: How to open ports in "your router model name" and see the guide. If the **Port 5369 is not open**, it will not work.

## LET'S GET STARTED!
Start your Billiecoin wallet and wait for your wallet to fully sync with the network.

![](https://billiecoin.green/wiki/bmn2.png)

## Double check to make sure we are full sync(could take 30 min+)

In Menu Click >Tools >Debug console

Enter the following command: `getblocktemplate` and press ENTER.

![](https://billiecoin.green/wiki/getblocktemplate.png)

You should see multiple lines like above. **error code: -10 = Not Sync**

In Menu Click >Settings >Options then Wallet TAB - Check mark the Show Masternodes Tab.

![](https://billiecoin.green/wiki/bmn3.png)

Next in Menu Click >Tools >Debug console

Enter the following command: "`masternode genkey`" and press ENTER.

You will see a long string of numbers and letters.

On your Desktop, create a new notepad file. copy/paste this string to the notepad file. This is the key you will need to verify your Masternode later in the process.

Enter the following command: "`getaccountaddress 0`" and press ENTER.

This will generate your new Masternode's receiving address!

Please copy/paste this string to the notepad file, as well.

![](https://billiecoin.green/wiki/bmn4.png)

### Financing your Masternode (depositing 25,000 BILCO to your "0" address)

Please check your wallet Overview screen. If you see that the big button under PrivateSend says "Stop PrivateSend Mixing", please click on it to disable PrivateSend. If you see that the button says "Start PrivateSend Mixing", you are good to go to the next step:

From wherever you currently hold your 25,000 BILCO (exchange, another Billiecoin wallet, even a different address in the same wallet), please send your Billiecoins to your new "0" Masternode receiving address in your wallet. Make sure the "PrivateSend" checkbox is unchecked.

IMPORTANT: You must send EXACTLY 25,000 BILCO to this address, no more, no less, to be eligible to run a Masternode!

![](https://billiecoin.green/wiki/bmn5.png)

Once you have initiated the transaction, you must wait for 15 confirmations so your address is eligible to be associated with your new Masternode. This usually takes a maximum of 30 minutes.

## You are now ready to configure!

### First, You need to create a customized billiecoin.conf file.

In Menu Click >Tools >Open Wallet Configuration File

![](https://billiecoin.green/wiki/openconf.png)

### Copy/paste the following
```
#----
rpcuser=XXXXXXXXXXXXX
rpcpassword=XXXXXXXXXXXXXXXXXXXXXXXXXXXX
rpcallowip=127.0.0.1
rpcport=5379
#----
listen=1
server=1
daemon=1
maxconnections=256
logtimestamps=1
#--------------------
masternode=1
masternodeprivkey=XXXXXXXXXXXXXXXXXXXXXXX
```

Customize this file by replacing the four fields in XXXXXXXXXXXXX.

Please note: rpcuser and rpcpassword can be anything, but it cannot have any special characters such as $,#,!, only letters and/or numbers. The masternode privkey is the one that you generated in your wallet and copied to your notepad file earlier.

### Next, you need to create a masternode.conf file on your Windows PC, to link with it.

In Menu Click >Tools >Open Masternode Configuration File

![](https://billiecoin.green/wiki/openmnconf.png)

The masternode.conf file needs to have the following information:

**LABEL:** A one word name you make up to call your node (ex. MN1)
**MN IP :** PORT: Your masternode IP, and the port is always 5369.
**MASTERNODEPRIVKEY:** This is the result of your "masternode genkey"
**TRANSACTION HASH:** The collateral tx. hash from the 25,000 BILCO deposit.
**INDEX:** The Index is always 0 or 1.

The MN IP and MASTERNODEPRIVKEY should already be in your notepad file, and the LABEL you make up yourself, so you just need to find out the TRANSACTION HASH and INDEX. To get your transaction hash and index, open your wallet and go to TOOLS=>DEBUG CONSOLE.

On the command line, enter "`masternode outputs`".

You will get a string that looks like this:
```
{
"06e38868bb8f9958e34d5155437d009b72dff33fc28874c87fd42e51c0f74fdb" : "0",
}
```
he long string is your transaction hash, and the last number is the index. You now have all the information you need.

The masternode.conf must look like this (no spaces between MN IP and PORT):

**LABEL MN IP:** PORT MASTERNODEPRIVKEY TRANSACTIONHASH INDEX

**Example:** MN1 52.14.2.67:5369 XXXXXXXXXXXXXXX XXXXXXXXXXXXXXX 0

Great! You now need to save this file in the same folder as your wallet.dat. If you didn't change it, this folder should be here: C:\users\YOURUSERNAME\AppData\Roaming\BilliecoinCore You may need to enable the "view hidden files" feature in your Windows Explorer to see this folder.

---- Please note, make sure that you save under file type "All files" as Windows will default to a text file. It must be saved as a .conf file in order to work. Please verify it is saved as a .conf file! ----

Please shut down and re-start your Billiecoin Core QT wallet. This is so the program recognizes the masternode.conf and is ready for masternode activation.

### Sentinel Installation

You must install Sentinel. Sentinel is a watchdog for your node which communicates to the network that your node is working properly.

### To Install

First, Download Sentinel for Windows here: [https://github.com/billiecoin/sentinel-win64/releases](https://github.com/coldwallet2020/sentinel-win64/releases)

Extract the archive, open:  sentinel.conf and just make sure that billiecoin_conf points to the
right C:\Users\(yourusername)\AppData\Roaming\BilliecoinCore\billiecoin.conf folder.

![](https://billiecoin.green/wiki/bbb.png)

You can now save the file. Start your Billiecoin wallet first and then run sentinel.exe

![](https://billiecoin.green/wiki/startsentinel.png)

When Sentinel opens, you can choose option 1 and head over to your wallet.

In Menu Click >Tools >Debug console

Enter the following command: `mnsync status` and press ENTER.

This is what you're waiting to see:

AssetId 999, all trues, one false, and a FINISHED. Keep issuing mnsync status until it looks like this:

![](https://billiecoin.green/wiki/mnsync.png)

At this point, your remote masternode is synchronized and chatting with the network but is not accepted as a masternode because it hasn't been introduced to the network by your collateral.

You may now start your masternode! Go back to your local wallet.

![](https://billiecoin.green/wiki/bmn8.png)

**MENU :** Masternodes
**CLICK :** ‘Start Missing’ -OR- Select new Masternode and click ‘Initialize masternode’
**You should see :** “MNx successfully started.”
**TIP :** Do not restart any masternodes you already have running or you will reset the rewards and end up waiting a long time to get paid again.

**Check for start, try, try, again**

In Menu Click >Tools >Debug console

Enter the following command: `masternode status` and press ENTER.

Did it work? You should see the message **"Masternode successfully started".**

## All done now! You are now a Masternode Master...

> **If you are getting error (-342: non-JSON HTTP response with '401 Unauthorized')**

> Then go check C:\Users\(yourusername)\AppData\Roaming\BilliecoinCore\billiecoin.conf and look for (see below)

> 1. Check for white-spaces.
> 1. Check for special characters. Only letters and digits (A-Z, a-z, 0-9)
> 1. Check for typo like rpc instead of rcp.
