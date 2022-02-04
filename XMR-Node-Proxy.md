**NOTE: This guide is outdated, and will be updated soon, in the meantime, you can use the instructions from: https://github.com/MoneroOcean/xmr-node-proxy***.  You should still be able to use our simple config file: https://raw.githubusercontent.com/The-GNTL-Project/Configs/master/XNP_config.json.


# Description
Here is our simple setup guide for XMR Node Proxy, using the Moneroocean maintained repository.

We recommend using XMR Node Proxy, when you are mining using more than 10 workers.  The proxy gains a massive boost over a basic pool by accepting that the majority of the hashes submitted will not be valid (does not exceed the required difficulty of the pool). Due to this, the proxy doesn't bother with attempting to validate the hash state nor value until the share difficulty exceeds the pool difficulty.

The proxy is extremely light weight.  Installation has been tested on Ubuntu Server 20.04.1 (minimal install), but can also work on other versions.
# Installation
## Pre-requisites
These are all required before you proceed:
1. A Computer with a minimum of 512MB RAM, and at least 5GB Disk Space.
1. Ubuntu Server 20.04 installed, with OpenSSH Server.
1. An SSH Client, such as puTTY.
## Install Updates
Lets update our server, using a screen session, in case we loose the SSH connection, this allows us to pickup where we left off:
1. SSH into the server, and run the following:
```
screen -S Install
sudo apt update && apt upgrade -y
sudo apt dist-upgrade -y
sudo reboot now
```
## Install XMR-Node-Proxy
Lets now install XMR-Node-Proxy, again, using a screen session, in case we loose the SSH connection:
1. SSH into the server, and run the following:
```
screen -S Install
CURUSER=$(whoami)
sudo apt -y install make g++ python libboost-dev libboost-system-dev libboost-date-time-dev libsodium-dev
cd ~
git clone https://github.com/MoneroOcean/xmr-node-proxy
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.0/install.sh | bash
source ~/.nvm/nvm.sh
nvm install v8.11.3
nvm alias default v8.11.3
cd ~/xmr-node-proxy
npm install || exit 1
npm install -g pm2
wget -O config.json https://raw.githubusercontent.com/The-GNTL-Project/Configs/master/XNP_config.json
openssl req -subj "/C=IT/ST=Pool/L=Daemon/O=Mining Pool/CN=mining.proxy" -newkey rsa:2048 -nodes -keyout cert.key -x509 -out cert.pem -days 36500
cd ~
pm2 status
sudo env PATH=$PATH:`pwd`/.nvm/versions/node/v8.11.3/bin `pwd`/.nvm/versions/node/v8.11.3/lib/node_modules/pm2/bin/pm2 startup systemd -u $CURUSER --hp `pwd`
sudo chown -R $CURUSER. ~/.pm2
pm2 install pm2-logrotate
source ~/.bashrc
pm2 set pm2-logrotate:retain 14
exit
```
# Configuration
We will now configure the proxy for our needs.  We have already downloaded our base **config.json**.  Change it to suit your needs, and restart the proxy for the changes to take effect.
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
1. Continuing in the SSH session, run through the following steps:
```
cd ~/xmr-node-proxy/
pm2 start proxy.js --name=proxy --log-date-format="YYYY-MM-DD HH:mm:ss:SSS Z"
pm2 save
```
# Monitoring the Proxy
The proxy has a live log monitor, accessible via the console, and it also has a web stats page showing connected miner stats.
* Continuing in the SSH session, to opening up log monitor:
  * `pm2 log` - This will show you a live auto-scrolling log.  Use `CTRL-C` to exit out of log monitor.
* Web stats are available at `http://PROXYHOSTNAME_OR_IPDDRESS:8081/`.