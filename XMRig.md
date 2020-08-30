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
1. Pool port, typically `100nn`, `nn` being the last to digits unique to the pool.  See https://COIN.pool.gntl.co.uk/#/help/config_generator for guidance. e.g. `10009`
1. Wallet Address for the `COIN`.
## Download and Extract
Let's now download and extract the required software:
`XMRig-n.n.n-Including-AMD-BKdilse.7z` - This is the CPU & AMD (opencl) Miner.  This is always required.
`XMRig-n.n.n-NVIDIA-DLLs-Only.7z` - This is the NVIDIA (cuda) DLLs.  Only required if you want to use NVIDIA GPU for Mining.

NOTE: Equilibria uses the `CN/GPU` Algorithm, which is not supported in the latest releases of XMRig, so grab `v5.9.0`.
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
   1. Change the following section, with the details of the `COIN` you are mining, and then Save and Close `Notepad`:
```
"url": "COIN.pool.gntl.co.uk:100nn",
"user": "WALLET_ADDRESS",
"pass": "WORKER_ID:EMAIL_ADDRESS or just WORKER_ID",

e.g:

"url": "xmr.pool.gntl.co.uk:10009",
"user": "49ViJcGQQby765Np8yMaRz71eHXLhd7KiQMCqoqRKDGi5FKvmn1RoBj2BdxzpBmfhTUogZyoTKG3WgqTTWAiG9zJ26fVVoo",
"pass": "Desktop01:support@gntl.co.uk",
```
## Launch the Miner
Let's now launch XMRig, and start mining:
1. Run `xmrig.exe` (as Administrator)
   1. You should now be mining.  Any issues, contact us on Discord for support.