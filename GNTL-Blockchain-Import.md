# Description
This is an example of how to import the GNTL blockchain using the bootstrap file, which has previously been exported.  We will be using Debian/Ubuntu as our distribution, the commands may differ for other distributions.

Where you see `USERNAME`, substitute this to your username being used to log into the system, e.g. `bkdilse`

# Installation
## Pre-requisites
These are all required before you proceed:
1. Latest [GNTL Release](https://github.com/The-GNTL-Project/gntl/releases/latest) already extracted in `~/gntl`.

## Download the Bootstrap file
Download the latest version:
```
cd ~
wget https://explorer.gntl.cash/downloads/gntl_bootstrap_daily
```

## Import the Bootstrap file:
Run the following to start the import:
```
cd ~/gntl
./gntl-blockchain-import --input-file ~/gntl_bootstrap_daily
```
You will see the import progress status.  The block height will be scanned, and then the import will commence.

## Clean up:
Once the import is complete, start the Daemon as normal.  You can now delete the downloaded export:
```
rm ~/gntl_bootstrap_daily
```
