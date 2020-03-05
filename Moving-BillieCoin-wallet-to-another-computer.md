**System 1:** To move your wallet to another computer first you need to locate the associated data and config files of your existing wallet. If you haven’t set a custom data directory then all your core wallet files will remain in the following location.

**Windows:** _C:/users/username/appdata/roaming/BilliecoinCore/_

**Linux:** _~/.billiecoin/_

**Mac:** _~/Library/Application Support/BilliecoinCore/_

The above location is where you’ll find your Billiecoin Core blockchain files including wallet.dat.

Also note that in Windows, by default the AppData directory will be hidden.

**System 2:** First download and install the wallet in your new computer. Once done run it and then close it which will automatically create all the necessary files in the above specified directory. Now copy wallet.dat from **system 1** to the appropriate wallet directory on **system 2**.

**NOTE:** If you are running Masternodes with that wallet then also transfer the file masternode.conf

**Example:** Copy wallet.dat from system 1: _C:/users/username/appdata/roaming/BilliecoinCore/_  to system 2: _C:/users/username/appdata/roaming/BilliecoinCore/_

Once the wallet.dat is copied you can open wallet in your new system and start using it.

_Remember to not delete wallet and its files from your old computer until unless you’ve successfully migrated. Also remember to often backup your wallet files before making any changes._