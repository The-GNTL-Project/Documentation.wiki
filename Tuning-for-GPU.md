# Description
This guide will help you tune your GPU for mining.
# Installation
## AMD Vega cards
### Pre-requisites
These are all required before you proceed, and files are available from our Discord Server:
1. Administrator privileges - The Registry files need to write to the Computer registry, so ensure you have this prior to continuing.
1. OverdriveNTool v0.2.2 - Used to configure voltage and clock speeds of the GPU(s).
1. Environment_Variables.reg - Used to set optimum values for the environment.
1. Disable_Crossfire_Ulps.reg - Used to disable AMD Crossfire, needed if you are using multiple GPUs.
1. 1100mhz_hbm_ad_905mv.reg - Used to set the Soft Powerplay Table entries for your AMD Vega cards
### Install and Configure to our requirements

We will now install and configure the downloaded files, to our requirements.  Paths can be substituted to whatever you are using:
1. Copy all files over to C:\Miner\Config\.
1. Double-click on `Environment_Variables.reg`, and accept the prompts to merge the file into your computers registry.
1. From the Start Menu, search for `Registry Editor`, and click `Run as Administrator`.
   1. Navigate down to `[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}`.
   1. Have a look through the sub-keys (number depends on how many GPUs you have), e.g. `0001`, `0002`, `0003`.  In the sub-keys, you are looking for the Name `DriverDesc`, and the resulting Data value, which should indicate the AMD card.  You need to make a note of each sub-key that contains the AMD card.
   1. Close `Registry Editor`.
1. Open `1100mhz_hbm_ad_905mv.reg` and `Disable_Crossfire_Ulps.reg` files in Notepad.
   1. These 2 files contains sub-key blocks from `0001` to `0013`.  You can now add/remove or edit the blocks in these files to match your environment, and Save and Close the Notepad windows.
1. Double-click both `1100mhz_hbm_ad_905mv.reg` and `Disable_Crossfire_Ulps.reg`, and accept the prompts to merge the file into your computers registry.
1. Reboot your computer.

*** more to do ***
## NVIDIA cards
