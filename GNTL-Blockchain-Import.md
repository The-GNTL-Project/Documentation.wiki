# Description
This is an example of how to import the GNTL blockchain, which has previously been exported.  We will be using Debian/Ubuntu as our distribution, the commands may differ for other distributions.

Where you see `USERNAME`, substitute this to your username being used to log into the system, e.g. `bkdilse`

# Installation
## Pre-requisites
These are all required before you proceed:
1. Latest [GNTL Release](https://github.com/The-GNTL-Project/gntl/releases/latest) already extracted.
1. Copy of the [GNTL Blockchain Export](https://TBD).

## Copy Blockchain Export
Copy the downloaded export to:
```
/home/USERNAME/gntlblockchain
```

## Import the Blockchain:
From the location where the latest GNTL Release is, run the following to import the blockchain:
```
./gntl-blockchain-import gntlblockchain
```
You should see the import progress status.  The blockchain will be imported to:
```
~/.gntl/
```

## Clean up:
Once the import is complete, start the Daemon as normal.  You can now delete the downloaded export from:
```
/home/USERNAME/gntlblockchain
```
