# Description
This is an example of how to download the GNTL Blockchain, which is updated live.  We will be using Debian/Ubuntu as our Linux distribution, the commands may differ for other distributions.  You can use the same download links for Windows, just download the file to **C:\ProgramData\GNTL\lmdb\data.mdb**.

Where you see `USERNAME`, substitute this to your username being used to log into the system, e.g. `bkdilse`

# Installation
## Pre-requisites
These are all required before you proceed:
1. Latest [GNTL Release](https://gntl.cash/pages/downloads.html) already extracted in `~/gntl`.

## Prepare File System
Create the Directory:
```
cd ~
mkdir -p .gntl/lmdb
```

## Download the Blockchain Database
Download the live version, from one of these source locations (Primary):
```
cd .gntl/lmdb
wget -O data.mdb https://de01-rn.gntl.cash/GNTLChain #Frankfurt 1
wget -O data.mdb https://de02-rn.gntl.cash/GNTLChain #Frankfurt 2
wget -O data.mdb https://de03-rn.gntl.cash/GNTLChain #Frankfurt 3
wget -O data.mdb https://de04-rn.gntl.cash/GNTLChain #Frankfurt 4
```
Download the live version, from one of these source locations (Backup):
```
cd .gntl/lmdb
wget -O data.mdb https://de01-rn.gntl.uk/GNTLChain #Frankfurt 1
wget -O data.mdb https://de02-rn.gntl.uk/GNTLChain #Frankfurt 2
wget -O data.mdb https://de03-rn.gntl.uk/GNTLChain #Frankfurt 3
wget -O data.mdb https://de04-rn.gntl.uk/GNTLChain #Frankfurt 4
```

Once the download is complete, you can start `gntld` normally, and it will download additional blocks, missed whilst you were downloading.
