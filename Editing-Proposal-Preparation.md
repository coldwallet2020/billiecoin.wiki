### Preparation

1) Choose a proposal name
   * Proposal names are limited to 20 characters.
   * Choose a unique proposal name to to prevent voter confusion.
   * The currently active proposals can be found by visiting http://soon
2) Choose your payment amount and cycle duration.
   * The payment amount is fixed. You cannot vary your payment across cycles.
   * For instance: request 10,000 Billiecoins for 6 cycles to receive a total of 60,000 Billiecoins.(not available in BETA, 
     1 cycle)
3) Write your proposal webpage/forum post
   * Explain your project.
   * Introduce yourself. Include your qualifications, experience and contact information for questions.
   * Estimate and outline the project requirements, progress milestones, and deliverables.
     * Continued funding may depend on reaching your stated goals.
     * The more detail the better. This page is your marketing and sales pitch.
   * Justify your funding request
     * Explain how the funds will be used. Detail your expenses and profit.
4) Shorten your proposal web-page/forum post url
   * Use a url shortening service such as: https://goo.gl/ or https://tinyurl.com/
5) Select your funding cycle start block
   * Choose a date far enough in the future to allow time for your proposal to be discussed and gain support.
   * Allow at least one cycle (calendar month) for most proposals.
   * Consider longer incubation periods for larger funding requests.
6) Generate and backup your funding address
   * create a new address using one of:
      * the wallet interface "file -> receiving addresses... -> New button"
      * the debug console command 'getnewaddress'
   * create a backup of this new private key using one of:
      * the wallet interface "file -> backup wallet"
         * save to different media (usb key or second hard drive) -- in case of primary hard drive failure
      * the debug console command 'dumpprivkey <payment address>'
         * the output of the above command is called a WIF (Wallet Import Format) and is an unprotected private key
         * possession of the WIF means possession of the funds -- protect it accordingly
         * carefully write it down or
            * store it in an encrypted container

### Structure

The following information is required to create a proposal:

* proposal-name -- a unique label, 20 characters or less
* url -- a proposer-created webpage or forum post containing detailed proposal information
* payment-count -- how many cycles the proposal is requesting payment (only one in BETA)
* block-start -- the requested start of proposal payments
* Billiecoin-address -- the address to receive proposal payments
* monthly-payment-Billiecoin -- the requested payment amount

### Persistence

* Proposals become active one day after submission.
* Proposals will remain visible on the network until they are either disapproved or the proposal's last payment-cycle is reached.
* Approval occurs when yes votes minus no votes equals 10% or more of the total available votes.
* Disapproval occurs when no votes minus yes votes equals 10% or more of the total available votes.
* The total available votes is the count of online and responding masternodes and can be seen by running the command 'masternode count' in any wallet debug window.

### Submitting

To prevent mistakes and loss of collateral funds, make sure you've completed all the tasks in the checklist below before submitting your proposal to the network.

**Proposal Checklist**

* proposal name
   * is 20 characters or less in length
   * does not match any currently active proposal names
* URL
   * is a shortened url and retrieves proposal page
* proposal page
   * contains enough information for voters to decide their vote
* payment amount
   * is reasonable compensation for project scope
* payment count
   * is appropriate compensation for project duration
* payment address
   * is backed up
* payment start Date
   * is far enough in the future to allow for discussion and to gather voting support

### Commands

Once prepared, submitting the proposal to the network requires running the following two commands.

The first command (prepare) will create your collateral transaction.

_**The collateral transaction must mature (reach six confirmations (about 10 minutes)) before running the second command.**_

The second command (submit) publishes your proposal for voting.

**When you are ready to create your network proposal, go to [http://proposal.billiecoin.green](http://proposal.billiecoin.green) to complete the process. **

**Next steps**

Once you have completed submitting your proposal to the network, it's time to get the word out.
Use social media to announce your proposal and contact community members to begin a discussion and gather voter support.