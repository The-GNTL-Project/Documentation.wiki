# Description
WalletCLI is available with almost all coins, and is much more stable than using a GUI Wallet, and is a low footprint on your PC, and it does not even have to be installed, as it's portable.

The paths used in these instructions are examples, so feel free to substitute them.

Some WalletCLI's use slightly different parameters, so we have shown an example from the common ones.  If you see errors, just type in `--help` after the executable to show you the list of parameters.

Where you see `PORT`, substitute this to the coin's remote node port, which is shown on the Pool's homepage, as the Remote Node.

Where you see `COIN`, substitute this to the coin's Name, e.g. `monero`

# Installation
## Pre-requisites
These are all required before you proceed:
1. Download link to WalletCLI.
1. Port used by remote node.
## Download and Extract
Let's now download and extract the required software:
1. Download the WalletCLI zip file from the coin's download link, or github repository.
1. Extract the WalletCLI to a suitable location, e.g. `C:\Data\WalletCLI\`.
1. You can now safely delete all files in the extracted location, apart from the `COIN-wallet-cli.exe`, as you will be using a remote daemon (unless you would like to run your own Daemon).
## Create your Wallet
Let's create the wallet and perform an initial sync with GNTL's remote node.  NOTE: The folder structure for the wallet location must exist, as the WalletCLI is unable to create the structure for you:
1. Launch a Command Prompt.
   1. Change to the extracted zip location, e.g. `cd /d C:\Data\WalletCLI\`.
   1. Create a new wallet by running `COIN-wallet-cli.exe --daemon-address node.pool.gntl.co.uk:PORT --trusted-daemon --generate-new-wallet=C:\Data\Wallets\COIN`.
      1. Follow the on screen instructions, which will create your wallet
      1. Assign it a strong password.
      1. Choose your language.
      1. Note down your Wallet Address.
      1. Note down you Recovery Seed (around 25 words) and in a secure location (as this is used to restore your wallet in the future).
      1. For the `daemon is not set up to background mine` option, choose `No`.
      1. The wallet will sync with the remote node, and should be quick, as it's brand new.
      1. Type in `exit` and press enter, to exit the wallet.
   1. You should now be back at the Command Prompt, which you can now close.
## Wallet Launcher
Let's now create a batch file, which you to launch, sync and use your wallet:
1. Create the file `C:\Data\WalletCLI\COIN-Wallet.cmd` using `Notepad`, with the following content (changing the variables):
```
@echo off
START "COIN Wallet" C:\Data\WalletCLI\COIN-wallet-cli --trusted-daemon --daemon-address node.pool.gntl.co.uk:PORT --wallet-file=C:\Data\Wallets\COIN
```
2. You can now launch your wallet using the batch file, as and when you need to.
3. Type `exit` to save and close the wallet each time, do not just close the Command Prompt, else the wallet will not save.
# Wallet Recovery
Let's look at how you can recover/restore your wallet, if it has become corrupted, deleted, or you have just forgotten your password:
1. Launch a Command Prompt.
   1. Change to the extracted zip location, e.g. `cd /d C:\Data\WalletCLI\`.
   1. Restore your wallet by running `COIN-wallet-cli.exe --daemon-address node.pool.gntl.co.uk:PORT --trusted-daemon --generate-new-wallet=C:\Data\Wallets\COINnew --restore-deterministic-wallet`.
      1. Follow the on screen instructions, which will restore your wallet from the Seed Phrase (which you would have saved when creating the wallet).
      1. For `Specify Electrum seed`, type/paste in your Seed Phrase (the 25 or so words).
      1. For `Enter seed offset passphrase`, you normally leave blank, unless you have one.
      1. Assign it a strong password.
      1. You should now see your the Wallet Address you are restoring, and it should match your Wallet Address.
      1. For `Restore from specific blockchain height`, only type in the height a few blocks before your 1st transaction, or a date.  If in doubt, leave it blank.
      1. For the `daemon is not set up to background mine` option, choose `No`.
      1. The wallet will sync with the remote node, it will take a few minutes, depending on various factors, such as Internet traffic, the number of transactions to sync, height specified.
      1. For `Enter password (output received)`, just type in your new password.
      1. Once the sync is complete, you should see your balance.
      1. Type in `exit` and press enter, to exit the wallet.
   1. You should now be back at the Command Prompt, which you can now close.
# Useful Wallet Commands
Here are some useful commands you will need to use your wallet.  You can type in `help`, which shows you all the commands available, with an explanation of each, but we'll look at the common ones:

Open your wallet, either manually, or by using the `COIN-Wallet.cmd`.
* `balance` - Shows your Balance, where `Balance` is your total balance, and `Unlocked balance` is your available balance.
* `refresh` - Refreshes your wallet, in case the wallet lost an internet connection and stopped syncing.
* `rescan_bc` - re-scans the entire blockchain, which is sometimes required if your wallet is missing transactions.
* `show_transfers` - Shows all transfers in and out.
* `show_transfers in` - Shows all transfers that came in.
* `show_transfers out` - Shows all transfers that went out.
* `transfer` - Used to transfer coins.  Typical usage is:
   * `transfer address amount`.
* `sweep_all` - Transfer entire balance. Typical usage is:
   * `sweep_all address`.