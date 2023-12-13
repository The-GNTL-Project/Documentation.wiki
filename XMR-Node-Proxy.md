# Description
Here is our simple setup guide for XMR Node Proxy, using the Moneroocean maintained repository.

We recommend using XMR Node Proxy, when you are mining using more than 10 workers.  The proxy gains a massive boost over a basic pool by accepting that the majority of the hashes submitted will not be valid (does not exceed the required difficulty of the pool). Due to this, the proxy doesn't bother with attempting to validate the hash state nor value until the share difficulty exceeds the pool difficulty.

The proxy is extremely light weight.  Installation has been tested on Debian 11 (minimal install), but can also work on other versions.

# Installation

## Pre-requisites
These are all required before you proceed:
1. A Computer with a minimum of 512MB RAM, and at least 5GB Disk Space.
1. Debian 11 installed, with OpenSSH Server.
1. An SSH Client, such as puTTY.

## Create a User
If you do not have a user created, create one.
Change <USERNAME> and <PASSWORD> to whatever your username and password are:

```
adduser <USERNAME>
<PASSWORD>
```

## Add your user to sudoers
This must be done so the script can sudo up and do it's job.
```
sudo usermod -aG sudo <USERNAME>
echo "<USERNAME> ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/<USERNAME>
```
If you see an access denied message, do the following:
```
sudo su
echo "<USERNAME> ALL=(ALL) NOPASSWD:ALL" | tee /etc/sudoers.d/<USERNAME>
exit
```

## Install XMR-Node-Proxy
Lets now install XMR-Node-Proxy, again, using the bash installer script:

SSH into the server, and run the following:
```
sudo apt install curl
curl -L https://raw.githubusercontent.com/MoneroOcean/xmr-node-proxy/master/install.sh | bash
cd ~/xmr-node-proxy
wget -O config.json https://raw.githubusercontent.com/The-GNTL-Project/Configs/master/XNP_config.json
source ~/.bashrc
pm2 start proxy.js --name=proxy --log-date-format="YYYY-MM-DD HH:mm:ss:SSS Z"
pm2 save
pm2 set pm2-logrotate:retain 14
```

# Configuration
We will now configure the proxy for our needs.

## Edit the installed Config File
Edit **~/xmr-node-proxy/config.json** using your preferred editor, and change the following fields, to match your own details.  You may also change other parameters, such as ports:
```
"hostname": "POOL_URL",
"port": POOL_PORT,
"username": "YOUR_WALLET_ADDRESS",
"password": "YOUR_WORKER_NAME:YOUR_EMAIL_ADDRESS or just WORKER_NAME",
```

# Run the Proxy
We will now start the proxy so it loads our configuration.
Continuing in the SSH session, run through the following steps:
```
cd ~/xmr-node-proxy/
pm2 start proxy.js --name=proxy --log-date-format="YYYY-MM-DD HH:mm:ss:SSS Z"
pm2 save
```

# Force PM2 to spawn proxy
PM2 may not always resurrect the proxy start-up, so let's force it by running the following, which will spit out a command line, which we **must** run:
```
pm2 startup
```
Example Output from the **pm2 startup** command:
```
sudo env PATH=$PATH:/home/USERNAME/.nvm/versions/node/v14.17.3/bin /home/USERNAME/.nvm/versions/node/v14.17.3/lib/node_modules/pm2/bin/pm2 startup systemd -u USERNAME --hp /home/USERNAME
```

# Start Mining to the Proxy
Point your miner to the proxy **IP/HOSTNAME:7000**, and start mining.

# Monitoring the Proxy
The proxy has a live log monitor, accessible via the console, and it also has a web stats page showing connected miner stats.
* Continuing in the SSH session, to opening up log monitor:
  * `pm2 log` - This will show you a live auto-scrolling log.  Use `CTRL-C` to exit out of log monitor.
* Web stats are available at `http://PROXYHOSTNAME_OR_IPDDRESS:8081/`.