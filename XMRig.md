## Table of Contents

  - [Description](#description)
  - [Install and Run](#install-and-run)
    - [Windows](#windows)
      - [Pre-requisites](#Pre-requisites)
      - [Download and Extract](#download-and-extract)
      - [Configure XMRig](#configure-xmrig)
      - [Launch the Miner](#launch-the-miner)
      - [Launch the Miner using Command Line](#launch-the-miner-using-command-line)
    - [Ubuntu](#ubuntu)
      - [Build from Source](#build-from-source)
      - [Download Config](#download-config)
      - [Launch the Miner](#launch-the-miner-1)
      - [Launch the Miner using Command Line](#launch-the-miner-using-command-line-1)
  - [Customization](#customization)
    - [Launching multiple instances to mine different coins](#launching-multiple-instances-to-mine-different-coins)
      - [Windows](#windows-1)
    - [Solo Mining to a Daemon](#solo-mining-to-a-daemon)
      - [Run the Daemon](#run-the-daemon)
      - [Configure XMRig](#configure-xmrig-1)
      - [Launch the Miner](#launch-the-miner-2)
  - [Troubleshooting](#troubleshooting)
    - [Common Errors](#common-errors)
    - [Enable Logging](#enable-logging)

# Description
XMRig is our preferred miner due the support and release life cycle being excellent.
XMRig is available with support for the majority of our Pools.
We have donated in the past, and do so every now and then, so we have gone ahead and compiled a 0% Fee version for use by our miners.

The paths used in these instructions are examples, so you need to substitute them for your ones:

Where you see **COIN**, substitute this to the coin's Ticker, e.g. **gntl**

Where you see **URL**, substitute this to the pools's URL, e.g. **pool.gntl.uk**

Where you see **PORT**, substitute this to the pool's port, e.g. **10007**

Where you see **WALLET_ADDRESS**, substitute this to your wallet address for the coin you are mining.

# Install and Run
## Windows
### Pre-requisites
These are all required before you proceed:
1. 7-zip.
1. Pool URL and Port, available on the PORT LIST page, on each COIN website, Pools Links are on https://pools.gntl.uk.
1. Wallet Address for the **COIN**.
1. A folder which has been excluded from your Anti-Virus software, because mining software will be flagged as malicious e.g. C:\Data\XMRig\.
### Download and Extract
Let's now download and extract the required software:
**NOTE**: Conceal and Equilibria use the **CN/GPU** Algorithm, which is not supported in the latest releases of XMRig, so grab **v5.9.0**.

**XMRig-vn.n.n-Windows-BKdilse.exe** - This is the CPU & OpenCL (AMD) Miner, and it's a self-extracting file. This is always required.

NOTE: Nvidia cards will require the XMRig package, as well as additional DLLs available on XMRig's Github.  There are compatibility issues with versions, so you need to try a version which works with your GPU.

https://github.com/xmrig/xmrig-cuda/releases/latest

1. Download required version of XMRig from the [GNTL Discord Server](https://discord.gntl.uk)
1. Extract XMRig to a suitable location, e.g. C:\Data\XMRig\.
### Configure XMRig
Let's configure XMRig using our customized **config.json** file:
1. Open **config.json** in **Notepad**.
   1. If you want to disable CPU mining, set it in the `cpu` section:
      1. `"enabled": false,`
   1. If you want to enable AMD GPU mining, set it in the `opencl` section:
      1. `"enabled": true,`
   1. If you want to enable NVIDIA GPU mining, set it in the `cuda` section:
      1. `"enabled": true,`
   1. Change the following section, with the details of the **COIN** you are mining, and then Save and Close **Notepad**.

**NOTE**: The email format can be first@domain.com, first.last@domain.com, but cannot be first.initial.last@domain.com (please contact support if you need this enabled):


2. You need to change this section, using the **examples** below. The `WORKER_ID` is what you want to call your miner, `WORKER_ID:EMAIL_ADDRESS` will allow payout threshold changes and email alerts:
```
"url": "COIN.gntl.uk:PORT",
"user": "WALLET_ADDRESS",
"pass": "WORKER_ID:EMAIL_ADDRESS or just WORKER_ID",
```

**e.g. 1** - Single worker (device), without E-Mail registration, using a single **config.json** file:
```
"url": "pool.gntl.uk:10007,
"user": "gnt1Th1KKdTgRsnP6TQovTKhNZpShQJ694b4ZMBTb4ySP8xDRKHb4neaP4mdMJJKpsKvy5unkTFo28vzCssDDG3s8kcKiJhNCL",
"pass": "Desktop01",
```

**e.g. 2** - Single worker (device), with E-Mail registration, using a single **config.json** file::
```
"url": "pool.gntl.uk:10007",
"user": "gnt1Th1KKdTgRsnP6TQovTKhNZpShQJ694b4ZMBTb4ySP8xDRKHb4neaP4mdMJJKpsKvy5unkTFo28vzCssDDG3s8kcKiJhNCL",
"pass": "Desktop01:john.doe@gmail.com",
```

**e.g. 3** - Single worker (device), using a single **config.json** file, assigning a static difficulty of 25000:
```
"url": "pool.gntl.uk:10007",
"user": "gnt1Th1KKdTgRsnP6TQovTKhNZpShQJ694b4ZMBTb4ySP8xDRKHb4neaP4mdMJJKpsKvy5unkTFo28vzCssDDG3s8kcKiJhNCL+25000",
"pass": "Desktop01",
```

**e.g. 4** - Multiple workers (devices), using a separate **config.json** files, one for each worker:
```
"url": "pool.gntl.uk:10007",
"user": "gnt1Th1KKdTgRsnP6TQovTKhNZpShQJ694b4ZMBTb4ySP8xDRKHb4neaP4mdMJJKpsKvy5unkTFo28vzCssDDG3s8kcKiJhNCL",
"pass": "Desktop01:john.doe@gmail.com",
```
```
"url": "pool.gntl.uk:10007",
"user": "gnt1Th1KKdTgRsnP6TQovTKhNZpShQJ694b4ZMBTb4ySP8xDRKHb4neaP4mdMJJKpsKvy5unkTFo28vzCssDDG3s8kcKiJhNCL",
"pass": "Laptop01:john.doe@gmail.com",
```

### Launch the Miner
Let's now launch XMRig, and start mining:
1. Run **xmrig.exe** (as Administrator)
   1. You should now be mining.  Any issues, contact us on Discord for support.
### Launch the Miner using Command Line
If you prefer the command method to launch XMRig, without a **config,json**, use this format:
```
xmrig.exe -o pool.gntl.uk:10007 -u gnt1Th1KKdTgRsnP6TQovTKhNZpShQJ694b4ZMBTb4ySP8xDRKHb4neaP4mdMJJKpsKvy5unkTFo28vzCssDDG3s8kcKiJhNCL -p Laptop01:john.doe@gmail.com --tls
```
## Ubuntu
### Build from Source
You have two build options here, so choose the appropriate one, run through the lines to prepare the build environment, obtain the source, and build it:

Default build (includes xmrig dev donation):
```
cd ~
sudo apt install git build-essential cmake libuv1-dev libssl-dev libhwloc-dev
git clone https://github.com/xmrig/xmrig.git
mkdir xmrig/build && cd xmrig/build
cmake ..
make -j$(nproc)
```
For 0% dev donation (if you would rather donate manually):
```
cd ~
sudo apt install git build-essential cmake libuv1-dev libssl-dev libhwloc-dev sed
git clone https://github.com/xmrig/xmrig.git
sed -i 's/5\;/0\;/g' xmrig/src/donate.h && sed -i 's/1\;/0\;/g' xmrig/src/donate.h
mkdir xmrig/build && cd xmrig/build
cmake ..
make -j$(nproc)
```
You should now be left with the **xmrig** binary in the build folder.  You can safely move this to a custom location, and then remove the source folder, e.g.:
```
mkdir ~/XMRig
mv xmrig ~/XMRig/xmrig
cd ~
sudo rm xmrig -r
```
The xmrig binary is now located in the folder **XMRig**, in your home location.

### Download Config
We have the GNTL customized config.json, which saves you enabling various options.
```
cd ~/XMRig
wget -O config.json https://raw.githubusercontent.com/The-GNTL-Project/Configs/master/XMRig_config.json
```
Use the [Configure XMRig](#configure-xmrig) section above, to configure the miner using your favorite editor.
### Launch the Miner
```
cd ~/XMRig
sudo ./xmrig
```
### Launch the Miner using Command Line
If you prefer the command method to launch XMRig, without a **config,json**, use this format:
```
./xmrig.exe -o pool.gntl.uk:10007 -u gnt1Th1KKdTgRsnP6TQovTKhNZpShQJ694b4ZMBTb4ySP8xDRKHb4neaP4mdMJJKpsKvy5unkTFo28vzCssDDG3s8kcKiJhNCL -p Laptop01:john.doe@gmail.com --tls
```

# Customization
## Launching multiple instances to mine different coins
### Windows
Here you will find a sample Command File, which launches multiple instances of XMRig with custom configs for different coins.

You must config each coin config with your desired mining settings, such as CPU/GPU threads, and turn on/off CPU/GPU mining.

You should also create the appropriate folder structure.  e.g. **C:\Data\XMRig** (containing the miner sofware), **C:\Data\XMRig\Configs** (containing the custom configs)
1. Open **Notepad** and paste in the following:

```
@echo off
set XMRIGPATH=C:\Data\XMRig
START powershell -Command "Start-Process -WorkingDirectory %XMRIGPATH% 'xmrig.exe' '--config=Configs\BLOC_config.json' -Verb runAs"
START powershell -Command "Start-Process -WorkingDirectory %XMRIGPATH% 'xmrig.exe' '--config=Configs\CONCEAL_config.json' -Verb runAs"
START powershell -Command "Start-Process -WorkingDirectory %XMRIGPATH% 'xmrig.exe' '--config=Configs\HAVEN_config.json' -Verb runAs"
```

1. Save the file to a suitable location and close **Notepad**, naming it **Start-XMRig.cmd** (be sure to change the **Save as type** to **All Files**).
1. Double-click the **Start-XMRig.cmd** to start mining, which will launch multiple instances of XMRig, using your custom configs.

## Solo Mining to a Daemon
**NOTE: v6 of XMRig have removed support for rx/arq, so it's not possible to use this to mine.  You will have to grab v5.n.n**

This will allow you to solo mine without using a pool. Be aware this is inadvisable for any coin with a high network hashrate, as your chances of finding a block alone are very slim.
### Run the Daemon
Run the daemon for your selected coin as per [the instructions here](https://github.com/The-GNTL-Project/Documentation/wiki/WalletCLI#run-the-daemon-optional), and wait for it to fully sync.  If you would like to run a Daemon on a Remote machine, be sure to add `--rpc-bind-ip 0.0.0.0 --confirm-external-bind` to the daemon run command, so it listens on all IP addresses rather than the localhost IP address.
### Configure XMRig
Once you have the daemon running you only need to change a few lines, depending on what you currently have setup, in the config file.  The following are mandatory.
```
"algo": "THE_ALGO_YOU_ARE_MINING",
"url": "IP_ADDRESS:PORT",
"user": "WALLET_ADDRESS",
"daemon": true,
"tls": false,
```
e.g. To point to a remote GNTL daemon:
```
"algo": "rx/arq",
"url": "192.168.1.10:16662",
"user": "gnt1Th1KKdTgRsnP6TQovTKhNZpShQJ694b4ZMBTb4ySP8xDRKHb4neaP4mdMJJKpsKvy5unkTFo28vzCssDDG3s8kcKiJhNCL",
"daemon": true,
"tls": false,
```
e.g. To point to a local GNTL daemon:
```
"algo": "rx/arq",
"url": "127.0.0.1:16662",
"user": "gnt1Th1KKdTgRsnP6TQovTKhNZpShQJ694b4ZMBTb4ySP8xDRKHb4neaP4mdMJJKpsKvy5unkTFo28vzCssDDG3s8kcKiJhNCL",
"daemon": true,
"tls": false,
```
### Launch the Miner
Run XMRig as you normally would.  You won't see shares being accepted, but you should see **accepted** once you've mined a block.

# Troubleshooting
## Common Errors
Here you will find some common error codes, and their meanings.
* `connect error: "operation cancelled"` or `connect error: "connection refused"` - You have not configured the `COIN.gntl.uk:100nn` values, or your public IP address may be in the Pools IP Blacklist, please contact Pool Support.
* `connect error: "permission denied"` - Your Anti-Virus or Firewall software may be blocking the miner executable.  Ensure you have created an exclusion for the miner folder.
* `read error: "end of file"` - You are trying to mine on a TLS port, but the config.json has the setting `"tls": false,`.  Change it to `"tls": true,`, and try again.
* `login error code: 4` - The version of XMRig is potentially incorrect, try a different version.
* `error: "Unauthenticated", code: -1` and `no active pools, stop mining` - Your hardware may require clock adjustments, power setting checks, as the device is struggling to hash.  Try applying some clock settings for your device, and try again.
* The miner does not connect to the pool, and connects to the Dev Pool instead using a % Fee.  This occurs when there is an issue with the config, so review the initial XMRig console, which should display the error it is seeing, correct your config, and try again.  If you do not see an initial error, you could be using an unsupported configuration, so seek advice from Pool Support.
* Difficulty is too high, or adjusting incorrectly.  The pool adjusts your difficulty automatically, but occasionally it is not correct.  Review the difficulty when it looks ok, and set it manually in the `config.json`, adding `+nnnn` after your wallet address, which sets a static difficulty, and try again.
## Enable Logging
This is how you enable logging, with an example path (note that the path is a little like Linux formatting):
1. Open `config.json` in `Notepad`.
   1. Change `"log-file": null,` to `"log-file": "C:/Miner/XMRig/xmrig.log"`.