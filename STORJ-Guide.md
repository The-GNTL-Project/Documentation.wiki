# Description
This is a work in progress for STORJ documentation. Outlined here are the basic steps to get your system setup to run storj and manage the nodes.

## Vocab
* Storj Node (Node) - Set aside block of storage dedicated to storj, typically a full HDD, 2TB or larger
* System (Server) - System that the node resides on
* Satellite - Storj Server
* Dashboard - Storj http interface
* Docker - Interface for controlling storj

# Installation
## Pre-requisites
Initial setup will assume a _single_ node is being configured on a Ubuntu 20 based system. 
1. Open an exception in your firewall and router for Port 28967. This port should forward to the server hosting your node.
1. You need to have a static IP, domain, or dynamic DNS setup. This will not be covered.
## Disk Setup
1. We will assume that you have a 3TB disk located at `/dev/sdc`.  
     `lsblk` --> Identify your storj disk (again, tutorial will treat this as `/dev/sdc`

     `fdisk /dev/sdc`, `d` to delete any existing partitions (ex. if `/dev/sdc1` exists), then:

     `g,n,w,q` - Set partition table to GPT, create `n`ew partition (accept defaults), `w`rite the table to disk, `q`uit

     `mkfs.ext4 /dev/sdc1` - Will format the partition you created as EXT4, for a 3TB disk, `lsblk` should report it as 2.7T

     `mkdir /mnt/storj_01` - The Storj node will reside here, never touch this directory, it belongs to Storj.

     `mount /dev/sdc1 /mnt/storj_01` - Mount your shiny new partition to its new home

     `ls -l /dev/disk/by-uuid/` - Look for your disk partition, copy its UUID (ex: `3d99a85e-64af-4915-b3fc-e4e95f5f287b`)

     `nano /etc/fstab` - Add a new row at the bottom of this file that reads as follows (using _your_ UUID, this is only an example):

     `UUID=3d99a85e-64af-4915-b3fc-e4e95f5f287b /mnt/storj_01         ext4    defaults        0       0`

If this process worked, then you have a new EXT4 disk mounted at `/mnt/storj_01` and will always mount there on reboot regardless of if your swap SATA connectors or move things around. Nice. Let's setup storj.
## Storj Initial Setup
This process is not exactly direct, or quick.  It requires first getting an authorization token, then generating a random key.  To get your token, visit: https://docs.storj.io/node/before-you-begin/auth-token.  Storj can't build a website properly, so you may need to disable all blocking, pi-hole, and use chrome or edge for it to work.  It may not work, you may need to contact them directly.  Your mileage may vary.  Let's say you got your token though, and are ready to blast off...here we go.

1. Install Identity software

     `curl -L https://github.com/storj/storj/releases/latest/download/identity_linux_amd64.zip -o identity_linux_amd64.zip && unzip -o identity_linux_amd64.zip && chmod +x identity && sudo mv identity /usr/local/bin/identity`
1. Create a new Identity (storagenode)

     `identity create storagenode` - ...and wait until you find a key with a difficulty of 36 (could take hours or days)
1. Authorize the Identity 

     `identity authorize storagenode [email:characterstring]` - Replace the square brackets with your authorization email ID

1. Confirm the Identity is correctly setup, the following command should return back two lines, `2`, and `3`

     `grep -c BEGIN ~/.local/share/storj/identity/storagenode/ca.cert && grep -c BEGIN ~/.local/share/storj/identity/storagenode/identity.cert`

[STILL WORKING ON IT]