_**You must vote at least three days before the Superblock is created or else your vote won't count. The exact deadline is 4320 blocks before the Superblock.**_

### Voting from Billiecoin Core Wallet or a Masternode

If you started your masternode using the Billiecoin Core Wallet, you can vote manually from Tools > Debug console, or directly from your masternode via SSH using Billiecoin-cli. 
```
gobject vote-many 49475fcb393785f7e89519add3124b75557a0be6dd9f55006f377497ebf77ce9 funding yes

gobject vote-many 49475fcb393785f7e89519add3124b75557a0be6dd9f55006f377497ebf77ce9 funding no

gobject vote-many 49475fcb393785f7e89519add3124b75557a0be6dd9f55006f377497ebf77ce9 funding abstain
```
Note that to vote from your masternode directly, you need to prefix the command with Billiecoin-cli. The command should be similar to the following:
```
billiecoin-cli gobject vote-many 49475fcb393785f7e89519add3124b75557a0be6dd9f55006f377497ebf77ce9 funding yes

billiecoin-cli gobject vote-many 49475fcb393785f7e89519add3124b75557a0be6dd9f55006f377497ebf77ce9 funding no

billiecoin-cli gobject vote-many 49475fcb393785f7e89519add3124b75557a0be6dd9f55006f377497ebf77ce9 funding abstain
```
Note this command will trigger a vote from all masternodes configured in masternode.conf. If you have multiple masternodes each with its own .conf file, or if you want to vote with only some of your masternodes, you must change the command from vote-many to vote. If your vote was successful, you should see a confirmation message reading Voted successfully.

_PS. You can change your vote from (yes to no) or (no to yes) by entering the the voting sting above, but you have to do so at least three days before the Superblock is created._

![](https://billiecoin.green/wiki/vote2.png)

You can also view a list of proposals in JSON format from the console to copy and paste the proposal hash for voting as follows:

`gobject list`