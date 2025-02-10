# Description
Here you will find detailed instructions about how staking works for GNTL Coin.

## Staking Details (still being agreed):
* Previous Node rewards will be replaced.
* Reward Fund: n% of Governance Earnings.
* Reward source: Governance Wallet.
* Node setup not required.
* On chain staking, manually activated via the CLI Wallet.
* Minimum stake: 100,000 GNTL.
* Increments: 10,000 GNTL.
* Maximum stake: No Limit.

# How to stake
## Prerequisites
* CLI Wallet (Main).
* CLI Wallet (Staking).
* 100,000 GNTL in your Main Wallet.

## Create 1 large output in Main Wallet (Optional)
- In Main Wallet, carry out the following:
```
transfer MAIN_WALLET_ADDRESS 100000
```
- Confirm the result shows **Transaction 1/1**, else the transfer will have to be repeated.
- Wait for the funds to unlock.
- Check Outputs:
```
unspent_outputs
```
- Confirm that there is an output of 100000, if not, repeat the transfer command above, until you have at least 1 output of 100000.

## Transfer funds to Stake Wallet
- In Main Wallet, carry out the following:
```
transfer STAKE_WALLET_ADDRESS 100001
```
- We are sending an extra 1 GNTL to cover fees, during staking.

# Monitoring