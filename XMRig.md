# Description
XMRig is our preferred miner due the support and release life cycle being excellent.
XMRig is available with support for the majority of our Pools.
We have donated in the past, and do so every now and then, so we have gone ahead and compiled a 0% Fee version for use by our miners.

The paths used in these instructions are examples, so feel free to substitute them.
Where you see `COIN`, substitute this to the coin's Ticker, e.g. `xmr`

# Installation
## Pre-requisites
These are all required before you proceed:
1. 7-zip.
1. The `COIN` you are mining, e.g. `xmr`.
1. Pool port, typically `100nn`, `nn` being the last to digits unique to the pool.  See https://COIN.pool.gntl.co.uk/#/ports for guidance. e.g. `10009`
1. Wallet Address for the `COIN`.
## Download and Extract
Let's now download and extract the required software:

1. `XMRig-n.n.n-Including-AMD-BKdilse.7z` - This is the CPU & AMD (opencl) Miner.  This is always required.
1. `XMRig-n.n.n-NVIDIA-DLLs-Only.7z` - This is the NVIDIA (cuda) DLLs.  Only required if you want to use NVIDIA GPU for Mining.

NOTE: Conceal and Equilibria use the `CN/GPU` Algorithm, which is not supported in the latest releases of XMRig, so grab `v5.9.0`.
1. Download required version of XMRig from the [GNTL Discord Server](https://discord.gg/4HyVA2A)
1. Extract XMRig to a suitable location, e.g. `C:\Data\XMRig\`.
## Configure XMRig
Let's configure XMRig using our customized `config.json` file:
1. Open `config.json` in `Notepad`.
   1. If you want to disable CPU mining, set it in the `cpu` section:
      1. `"enabled": false,`
   1. If you want to enable AMD GPU mining, set it in the `opencl` section:
      1. `"enabled": true,`
   1. If you want to enable NVIDIA GPU mining, set it in the `cuda` section:
      1. `"enabled": true,`
   1. Change the following section, with the details of the `COIN` you are mining, and then Save and Close `Notepad`.

**NOTE**: The email format can be first@domain.com, first.last@domain.com, but cannot be first.initial.last@domain.com (please contact support if you need this enabled):


2. You need to change this section, using the examples below. The `WORKER_ID` is what you want to call your miner, `WORKER_ID:EMAIL_ADDRESS` will allow payout threshold changes and email alerts:
```
"url": "COIN.pool.gntl.co.uk:100nn",
"user": "WALLET_ADDRESS",
"pass": "WORKER_ID:EMAIL_ADDRESS or just WORKER_ID",
```

e.g. 1 - Single worker (device), using a single `config.json` file:
```
"url": "xmr.pool.gntl.co.uk:10009",
"user": "49ViJcGQQby765Np8yMaRz71eHXLhd7KiQMCqoqRKDGi5FKvmn1RoBj2BdxzpBmfhTUogZyoTKG3WgqTTWAiG9zJ26fVVoo",
"pass": "Desktop01",

"url": "xmr.pool.gntl.co.uk:10009",
"user": "49ViJcGQQby765Np8yMaRz71eHXLhd7KiQMCqoqRKDGi5FKvmn1RoBj2BdxzpBmfhTUogZyoTKG3WgqTTWAiG9zJ26fVVoo",
"pass": "Desktop01:support@gntl.co.uk",
```

e.g. 2 - Multiple workers (devices), using a separate `config.json` file for each worker:
```
"url": "xmr.pool.gntl.co.uk:10009",
"user": "49ViJcGQQby765Np8yMaRz71eHXLhd7KiQMCqoqRKDGi5FKvmn1RoBj2BdxzpBmfhTUogZyoTKG3WgqTTWAiG9zJ26fVVoo",
"pass": "Desktop01:support@gntl.co.uk",

"url": "xmr.pool.gntl.co.uk:10009",
"user": "49ViJcGQQby765Np8yMaRz71eHXLhd7KiQMCqoqRKDGi5FKvmn1RoBj2BdxzpBmfhTUogZyoTKG3WgqTTWAiG9zJ26fVVoo",
"pass": "Desktop02",

"url": "xmr.pool.gntl.co.uk:10009",
"user": "49ViJcGQQby765Np8yMaRz71eHXLhd7KiQMCqoqRKDGi5FKvmn1RoBj2BdxzpBmfhTUogZyoTKG3WgqTTWAiG9zJ26fVVoo",
"pass": "Laptop01:support@gntl.co.uk",
```

e.g. 3 - Single worker (device), using a single `config.json` file, assigning a static difficulty of 25000:
```
"url": "xmr.pool.gntl.co.uk:10009",
"user": "49ViJcGQQby765Np8yMaRz71eHXLhd7KiQMCqoqRKDGi5FKvmn1RoBj2BdxzpBmfhTUogZyoTKG3WgqTTWAiG9zJ26fVVoo+25000",
"pass": "Desktop01",

"url": "xmr.pool.gntl.co.uk:10009",
"user": "49ViJcGQQby765Np8yMaRz71eHXLhd7KiQMCqoqRKDGi5FKvmn1RoBj2BdxzpBmfhTUogZyoTKG3WgqTTWAiG9zJ26fVVoo+25000",
"pass": "Desktop01:support@gntl.co.uk",
```

## Launch the Miner
Let's now launch XMRig, and start mining:
1. Run `xmrig.exe` (as Administrator)
   1. You should now be mining.  Any issues, contact us on Discord for support.
# Build from Source
## Ubuntu
Run the following to grab lines to prepare the build environment, obtain the source, and build it:

Default build (includes xmrig dev donation):
```
cd ~
sudo apt install git build-essential cmake libuv1-dev libssl-dev libhwloc-dev
git clone https://github.com/xmrig/xmrig.git
mkdir xmrig/build && cd xmrig/build
cmake ..
make -j$(nproc)
```
For 0% donation:
```
cd ~
sudo apt install git build-essential cmake libuv1-dev libssl-dev libhwloc-dev sed
git clone https://github.com/xmrig/xmrig.git
sed -i 's/5\;/0\;/g' xmrig/src/donate.h && sed -i 's/1\;/0\;/g' xmrig/src/donate.h
mkdir xmrig/build && cd xmrig/build
cmake ..
make -j$(nproc)
```
You should now be left with the `xmrig` binary in the build folder.  You can safely move this to a custom location, and then remove the source folder, e.g.:
```
mkdir ~/XMRig
mv xmrig ~/XMRig/xmrig
cd ~
sudo rm xmrig -r
```
The xmrig binary is now located in the folder `XMRig`, in your home location.

## Download the GNTL custom config.json file
```
cd ~/XMRig
wget https://raw.githubusercontent.com/GNTLMiningPools/Mining-Support/master/config.json
```
Configure using the examples above.

# Launching multiple instances to mine different coins
Here you will find a sample Command File, which launches multiple instances of XMRig with custom configs for different coins.

You must config each coin config with your desired mining settings, such as CPU/GPU threads, and turn on/off CPU/GPU mining.

You should also create the appropriate folder structure.  e.g. `C:\XMRig` (containing the miner sofware), `C:\XMRig\Configs` (containing the custom configs)
1. Open **Notepad** and paste in the following:

```
@echo off
set XMRIGPATH=C:\XMRig
START powershell -Command "Start-Process -WorkingDirectory %XMRIGPATH% 'xmrig.exe' '--config=Configs\BLOC_config.json' -Verb runAs"
START powershell -Command "Start-Process -WorkingDirectory %XMRIGPATH% 'xmrig.exe' '--config=Configs\CONCEAL_config.json' -Verb runAs"
START powershell -Command "Start-Process -WorkingDirectory %XMRIGPATH% 'xmrig.exe' '--config=Configs\HAVEN_config.json' -Verb runAs"
```

1. Save the file to a suitable location and close **Notepad**, naming it `Start-XMRig.cmd` (be sure to change the **Save as type** to **All Files**).
1. Double-click the `Start-XMRig.cmd` to start mining, which will launch multiple instances of XMRig, using your custom configs.
# Troubleshooting
Here you will find some common error codes, and their meanings.
* `connect error: "operation cancelled"` - You have not configured the `COIN.pool.gntl.co.uk:100nn` values, or your public IP address may be in the Pools IP Blacklist (possibly by error), please contact Pool Support.
* `connect error: "permission denied"` - Your Anti-Virus or Firewall software may be blocking the miner executable.  Ensure you have created an exclusion for the miner folder.
* `read error: "end of file"` - You are trying to mine on a TLS port, but the config.json has the setting `"tls": false,`.  Change it to `"tls": true,`, and try again.
* `error: "Unauthenticated", code: -1` and `no active pools, stop mining` - Your hardware may require clock adjustments, power setting checks, as the device is struggling to hash.  Try applying some clock settings for your device, and try again.
* The miner does not connect to the pool, and connects to the Dev Pool instead using a % Fee.  This occurs when there is an issue with the config, so review the initial XMRig console, which should display the error it is seeing, correct your config, and try again.  If you do not see an initial error, you could be using an unsupported configuration, so seek advice from Pool Support.
* Difficulty is too high, or adjusting incorrectly.  The pool adjusts your difficulty automatically, but occasionally it is not correct.  Review the difficulty when it looks ok, and set it manually in the `config.json`, adding `+nnnn` after your wallet address, which sets a static difficulty, and try again.
## Enable Logging
This is how you enable logging, with an example path (note that the path is a little like Linux formatting):
1. Open `config.json` in `Notepad`.
   1. Change `"log-file": null,` to `"log-file": "C:/Miner/XMRig/xmrig.log"`.