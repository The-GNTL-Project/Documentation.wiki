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
cp config_example.json config.json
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
We will now configure the proxy for our needs.  We will use the following config as a base for configuration:
## Base Config
Here is the content, which we will use as a base:
```
{
  "pools": [
    {
      "hostname": "xmr.pool.gntl.co.uk",
      "port": 30009,
      "ssl": true,
      "allowSelfSignedSSL": true,
      "share": 100,
      "username": "49ViJcGQQby765Np8yMaRz71eHXLhd7KiQMCqoqRKDGi5FKvmn1RoBj2BdxzpBmfhTUogZyoTKG3WgqTTWAiG9zJ26fVVoo",
      "password": "XMR-NODE-PROXY:support@gntl.co.uk",
      "keepAlive": true,
      "algo": null,
      "algo_perf": { "rx/0": 1, "rx/loki": 1 },
      "blob_type": "cryptonote",
      "default": true
    }
  ],
  "listeningPorts": [
    {
      "port": 7000,
      "ssl": true,
      "diff": 10000
    }
  ],
  "bindAddress": "0.0.0.0",
  "developerShare": 0,
  "daemonAddress": "127.0.0.1:18081",
  "accessControl": {
    "enabled": false,
    "controlFile": "accessControl.json"
  },
  "httpEnable": true,
  "httpAddress": "0.0.0.0",
  "httpPort": "8081",
  "httpUser": "",
  "httpPass": "",
  "addressWorkerID": false,
  "minerInactivityTime": 120,
  "keepOfflineMiners": 1,
  "refreshTime": 30,
  "theme": "light",
  "coinSettings": {
    "xmr":{
      "minDiff": 100,
      "maxDiff": 5000000000000,
      "shareTargetTime": 30
    }
  }
}
```
## Edit the installed Config File
We will use `nano` to edit the installed config file (replacing the contents with our own), but you can use which ever editor you prefer:
1. SSH into the server, and run through the following steps:
   1. `nano xmr-node-proxy/config.json`.
      1. Replace the contents with the Base Config (above).
You are now left with our Base Config.
## Configure this for our needs
1. Continuing in the editor, run through the following steps:
   1. `pools` section changes:
      1. `username` - Set this to your wallet address.
      1. `password` - Set this to a valid Worker name, typically WORKER:EMAIL@DOMAIN.COM.
   1. `listeningPorts` section:
      1. `port` - Set this to whatever port your individual miners will be connecting to the proxy on.
      1. `ssl` - Set this to either `true` or `false`, depending on your needs.  It's not essential in an internal environment.
      1. `diff` - You can customize the difficulty for your miners, but the default is acceptable.
## Save the changes
1. Continuing in the editor, run through the following steps:
   1. `CTRL-X`.
   1. `y`.
   1. Press Enter.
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