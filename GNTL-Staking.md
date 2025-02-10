# GNTL Coin Staking Guide
<img src="https://github.com/The-GNTL-Project/Images/raw/master/GNTL_Icon_Round_200x200.png" alt="GNTL Coin">

Copyright (c) 2021-2025, The GNTL Project

## Table of Contents

  - [Description](#description)
  - [Staking Details](#staking-details)
  - [How to stake](#how-to-stake)
  - [Monitoring](#monitoring)

# Description
Here you will find detailed instructions about how staking works for GNTL Coin.

## Staking Details:
* Node setup is not required.
* Supersedes previous Node rewards.
* Reward Source: n% of Governance Rewards (1% of block reward).
* On chain staking, manually activated via the CLI Wallet.
* Minimum stake: 100,000 GNTL.
* Additional Denominations: 10,000 GNTL.
* Maximum stake: No Limit.
* Minimum stake period: 20,160 Blocks (28 days, around a month).
* Maximum stake period: 120,960 Blocks (168 days, around 6 months).
* Go Live date: TBC

# How to stake
A separate Staking wallet will be used, to ensure that you don't lock up all funds.
## Prerequisites
* CLI Wallet (Main) - This is your normal wallet.
* CLI Wallet (Staking) - This is a dedicated Staking wallet, for which you will share certain details, still retaining privacy.
* 100,000 GNTL in your Main Wallet.

## Create 1 large output in Main Wallet (Optional)
You will likely have many outputs (smaller change) in your wallet.  These outputs can be combined into a larger output, making it easier to transact.  The way you do this is to send a larger transaction (being the total stake amount) back to yourself.
1. In Main Wallet, carry out the following:
```
transfer <MAIN_WALLET_ADDRESS> <AMOUNT>
```
NOTE: If the result does not show **Transaction 1/1**, this transfer will be split, so you will have to repeat this process once the funds are unlocked.

2. Wait for the funds to unlock (4 blocks to unlock).
3. Check Outputs:
```
unspent_outputs
```
4. Confirm that there is an output of `<AMOUNT>.000000000, number of keys: 1`, if not, repeat the transfer command above, until you have at least 1 output of `<AMOUNT>.000000000, number of keys: 1`.

## Transfer funds to Staking Wallet
1. In Main Wallet, carry out the following, adding an extra 1 GNTL to cover fees, during staking:
```
transfer <STAKING_WALLET_ADDRESS> <AMOUNT_PLUS_1_GNTL>
```
2. Wait for the funds to unlock (4 blocks to unlock).

## Stake Coins
1. TBC

# Monitoring