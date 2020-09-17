# Description
Here, you will find our frequently asked questions.

Where you see COIN, substitute this to the coin's Name, e.g. monero

### What is mining and why should I be interested?
Cryptocurrencies achieve decentralization via a process called mining. When new transactions are created, they need to be validated. Miners compete with each other to validate a group of transactions(a.k.a. block). The winning miner is paid a block reward and collects transaction fees for the work carried out. Block rewards are also how new coins are generated and help regulate the economy of the currency.

### How do I start mining?
You can start mining today if you have a computer that sits idle. Cyrpto can be mined on CPUs, GPU's or even a raspberry PI. To start mining you need to find the right mining software for your hardware and get going.

### What is pool mining?
If you are mining on a small scale, it becomes extremely hard and unpredictable to earn a stable profit on your mining income. Pool mining gives you the opportunity to join a group of miners and share earnings for a consistent payout.

### What is PPLNS?
PPLNS is short for pay per last N shares. It is a method to split miner earnings fairly based on rounds. PPLNS hence favours loyal pool members over pool hoppers.

### Is mining profitable?
Mining can be profitable depending on the conditions involved. Your primary cost is your electricity and the cost of your hardware.
It is not practical to calculate the exact amount you would earn as it depends on the total hash rate of the network, difficulty and your luck.
An accurate estimate of earnings of the pool can be calculated by observing average daily number of blocks found ... followed by some mathematics?

### How payouts work?
Once a block has been mined, it needs to reach maturity (Homepage shows Block Maturity Depth required), then payouts are calculated, followed by your Total Due being updated, and finally, payouts kick off an hour later. This is normal and is how the payment cycle is designed to work.
Every 1 hour a master payment check is executed which pays out all dues. If everything goes as planned all dues that exceed the set payment thresholds are paid out.
In case of a wallet lock up or failure, the pool automatically re-queues further checks at 15 minute intervals until all payments are successfully completed. Once everything is paid out the system returns to the hourly master cycle.

### Payout thresholds?
Payout threshold is the minimum amount that needs to be earned before the pool pays out to your wallet. Since transactions have a significant miner fees, it's cost effective to set a higher payout threshold for your pool.
To change your payment threshold, click the wrench after you login via "Login" button on the top right.
You could also adjust your payout threshold to regulate your payout schedule etc daily/weekly etc depending on your hash rate. NOTE: There is a known cache issue with the Pool UI, so you may have to open the browser in Private mode, to make sure changes are saved.

### IP Banning?
Your IP gets banned if you submit invalid shares to the pool server. This usually happens if your card is overclocked or unstable.
The ban is temporary and usually cleared in 15 mins.

### How Fixed / Variable Difficulty works
When you select a pool port, the starting difficulty only represents your initial setting. As soon as your miner starts submitting shares the server will try to adjust your difficulty to reflect your hash rate.
This assures you not creating too many or too few requests to your server optimizing bandwidth consumption and server loads.
Optionally you could set a fixed difficulty via your miner command line options, though if you set a difficulty too high, you could exceed the 60 seconds job limit and loose earnings.

### What is a block?
Transaction data is recorded in blocks.  New transactions are being processes by miners into new blocks which are added to the end of the blockchain.

### What is an orphan block?
An orphan is a block that didn't meet the requirement as a solution to the block found.  Also, there can be a situation where another pool or solo miner found the block solution first, and narrowly won the race.  Blocks are confirmed by hash verification by all the nodes on the coin's network.  If there is a consensus of which node (pool,solo) found it first, then that block is added to the block chain permanently with credit applying to that pool/solo/node.

### What is difficulty?
Difficulty is a measure of how difficult it is to find a hash below a given target.  The target difficulty changes from block to block based on the network hashrate attempted by all nodes on a coin network.

### What is luck?
Mining is probabilistic in nature: if you find a block earlier than you statistically should on average, you are lucky, and if it takes longer, you are unlucky.  A perfect pool would find a block on 100% luck value.  Less then 100% means the pool was lucky.  More then 100% means the pool was unlucky.  In the end, it balances out.  You can check the average luck the pool has on the last 25 blocks, on the pool's dashboard.

### How do I run my own CLI Local Daemon?
The Daemon executable is typically suffixed with a `d`, so to run it with basic parameters, you would run:
* `COINd --rpc-bind-ip 0.0.0.0 --confirm-external-bind --restricted-rpc`.

You can check for all available parameters by running `COINd --help`.

### How do I connect my CLI Wallet to my Local Daemon?
The wallet executable is typically named `COIN-wallet-cli', so you would run (replacing the daemon address, port, wallet location and password with the appropriate details):
* `COIN-wallet-cli --trusted-daemon --daemon-address 192.168.1.11:12345 --wallet-file=C:\Wallets\WALLETNAME --password X#$1Pd_z4~ta!3d`

### What coins can I mine?
Check out our Pools homepage https://pool.gntl.co.uk

### Hardware?
CPUs such as ARM, Intel, Xeon, and GPUs such as AMD and NVIDIA.

### Software?
We recommend XMRig.