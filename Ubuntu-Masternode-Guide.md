![](https://billiecoin.green/wiki/bmn1.png)

***
# Setup Version 1.0
Tested on Ubuntu 16.04 and 18.04

## BEFORE YOU BEGIN, YOU WILL NEED:
* 25,000 Billiecoins (BILCO)
* The latest Billiecoin wallet, which can always be found here [https://github.com/coldwallet2020/billiecoin/releases](https://github.com/coldwallet2020/billiecoin/releases)
* A command line program e.g. [http://www.putty.org](http://www.putty.org)
* A [VULTR](https://www.vultr.com/?ref=6881736) or [DIGITALOCEAN](https://m.do.co/c/e2c65321d0d2) account (or any root access Ubuntu server)
* An ability to follow instructions to the letter!!!

### Be aware, you are setting up a Masternode on a remote server, and keeping your Billiecoins on a local Windows PC. Your Billiecoins are never in danger from the remote server

### NOTE: Always do a backup of your WALLET.DAT if you have Billiecoins on your computer.

## LET'S GET STARTED!
Start your Billiecoin wallet and wait for your wallet to fully sync with the network.

![](https://billiecoin.green/wiki/bmn2.png)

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

## You are now ready to configure your Server!

Recommended: Ubuntu 16.04 or 18.04 (64 bit)

Server Size: 1 CPU with 2GB of RAM (will work on 512MB of RAM with a SWAP file see below)

If you have < 2GB of RAM on the system, you won’t be able to compile Billiecoin.  We’ll have to set up a swapfile.  If you have the required 2GB, feel free to skip to next step.
```
cd /var
touch swap.img
chmod 600 swap.img
dd if=/dev/zero of=/var/swap.img bs=1024k count=2000
mkswap /var/swap.img
swapon /var/swap.img
cd ..

echo "/var/swap.img    none    swap    sw    0    0" >> /etc/fstab

free
```

### You will now need to fire up the PuTTY program

Enter the following commands below in this order

```
sudo apt -y update
sudo apt -y install build-essential libssl-dev libdb++-dev libboost-all-dev libcrypto++-dev libqrencode-dev libminiupnpc-dev libgmp-dev libgmp3-dev autoconf autogen automake libtool autotools-dev pkg-config bsdmainutils software-properties-common libzmq3-dev libminiupnpc-dev libssl-dev libevent-dev

sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev -y

git clone https://github.com/coldwallet2020/billiecoin.git

sudo apt-get install joe

cd billiecoin
find . -name "*.sh" -exec sudo chmod 755 {} \;
./autogen.sh
./configure --without-gui
make

cd src

strip billiecoind
strip billiecoin-cli

cp billiecoind /usr/bin
cp billiecoin-cli /usr/bin

billiecoind -daemon
```
### Then wait until full sync(could take 15 min+) 

`billiecoin-cli getblocktemplate`

![](https://billiecoin.green/wiki/bmn6.png)

![](https://billiecoin.green/wiki/bmn7.png)

### You now need to create a customized .billiecoincore/billiecoin.conf file.
```
billiecoin-cli stop

cd /root/.billiecoincore

joe /root/.billiecoincore/billiecoin.conf
```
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
#--------------------
masternode=1
masternodeprivkey=XXXXXXXXXXXXXXXXXXXXXXX
externalip=XXX.XXX.XXX.XXX:5369
```

Customize this file by replacing the four fields in XXXXXXXXXXXXX.

Please note: rpcuser and rpcpassword can be anything, but it cannot have any special characters such as $,#,!, only letters and/or numbers. The masternode privkey is the one that you generated in your wallet and copied to your notepad file earlier, and externalip is your VPS's IP.

Once you have properly customized this file, CONTROL - K - X to save and exit. Now restart the daemon.

`billiecoind -daemon`

### Back on your Windows PC, there is one more thing you need to do....

Remember the billiecoin.conf file you created on your Server? You now need to create a masternode.conf file on your Windows PC, to link with it.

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

Install
```
sudo apt-get update
sudo apt-get install -y git python-virtualenv
cd /root/.billiecoincore

git clone https://github.com/coldwallet2020/sentinel.git
cd sentinel
```
`virtualenv venv`  _(if this command fails try installing this package and retry:)_ `sudo apt-get install -y virtualenv`

`venv/bin/pip install -r requirements.txt`

Test sentinel is alive and talking to the still sync'ing wallet

`venv/bin/python bin/sentinel.py`

> You might see: "billiecoind not synced with network! Awaiting full sync before running Sentinel." or “Invalid Masternode Status, cannot continue.”

Wait until the reindex has complete and the wallet has sync'd

`cd .. `   _(you should now be back in .billiecoincore)_

`billiecoin-cli mnsync status`

This is what you're waiting to see:

AssetId 999, all trues, one false, and a FINISHED. Keep issuing ./billiecoin-cli mnsync status until it looks like this:

```
{
"AssetID": 999,
"AssetName": "MASTERNODE_SYNC_FINISHED",
"Attempt": 0,
"IsBlockchainSynced": true,
"IsMasternodeListSynced": true,
"IsWinnersListSynced": true,
"IsSynced": true,
"IsFailed": false
}
```

At this point, your remote masternode is synchronized and chatting with the network but is not accepted as a masternode because it hasn't been introduced to the network by your collateral.

You may now start your masternode! Go back to your local wallet.

![](https://billiecoin.green/wiki/bmn8.png)

**MENU :** Masternodes
**CLICK :** ‘Start Missing’ -OR- Select new Masternode and click ‘Initialize masternode’
**You should see :** “MNx successfully started.”
**TIP :** Do not restart any masternodes you already have running or you will reset the rewards and end up waiting a long time to get paid again.

Now test sentinel has nothing to say
```
cd sentinel
venv/bin/python bin/sentinel.py
```
should return nothing but silence. This is how you know it's working, and your masternode is working.

> **If you are getting error (-342: non-JSON HTTP response with '401 Unauthorized')**

> Then go check /root/.billiecoincore/billiecoin.conf and look for (see below)

> 1. Check for white-spaces.
> 1. Check for special characters. Only letters and digits (A-Z, a-z, 0-9)
> 1. Check for typo like rpc instead of rcp.

### Create a crontab entry to wake sentinel every minute

`crontab -e`

Choose Joe as your editor. Add this line to the end of the file.
```
*/2 * * * * cd /root/.billiecoincore/sentinel && ./venv/bin/python bin/sentinel.py 2>&1 >> sentinel-cron.log
```
Press Control-K-X to save and exit.

**Check for start, try, try, again**

`billiecoin-cli masternode status`

![](https://billiecoin.green/wiki/bmn10.png)

Did it work? You should see the message **"Masternode successfully started".**

### Security is important on this side too, so you must now secure your Server. 

Enter the following commands:

`sudo apt-get update`

You will see a lot of things happening, just wait for them to stop.

`sudo apt-get install ufw`

**Enter the following commands EXACTLY (in this order) to set up your firewall:**

**Please note:** Make sure you enter the code in this order! If you do not, the program will not work! You can disable your firewall anytime by entering (as root;)): `ufw disable`
```
sudo ufw allow ssh/tcp

sudo ufw limit ssh/tcp 

sudo ufw allow 5369/tcp

sudo ufw logging on

sudo ufw enable

sudo ufw status
```
## All done now! You are now a Masternode Master...