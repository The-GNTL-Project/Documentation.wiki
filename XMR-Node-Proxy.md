# Description
Here is our simple setup guide for XMR Node Proxy, using the Moneroocean maintained repository.
We recommend using XMR Node Proxy, when you are mining using more than 10 workers.  The proxy gains a massive boost over a basic pool by accepting that the majority of the hashes submitted will not be valid (does not exceed the required difficulty of the pool). Due to this, the proxy doesn't bother with attempting to validate the hash state nor value until the share difficulty exceeds the pool difficulty.

In testing, we've seen AWS t2.micro instances take upwards of 2k connections, while t2.small taking 6k. The proxy is extremely light weight, and while there are more features on the way, it's our goal to keep the proxy as light weight as possible.
Installation has been tested on Ubuntu 16.04 Server LTS minimal install, but may also work on newer versions.
# Installation
## Pre-requisites
These are all required before you proceed:
1. Server with minimum of 512MB RAM, and at least 5GB Disk Space.
1. Ubuntu 16.04 Server LTS minimal installed, with Standard system utilities & OpenSSH Server.
1. An SSH Client, such as puTTY.
## Install Updates
Lets update our server, using a screen session, in case we loose the SSH connection, this allows us to pickup where we left off:
1. SSH into the server, and run the following:
```
screen -S Install
sudo apt-get update && apt-get upgrade -y
sudo apt-get dist-upgrade -y
sudo reboot now
```
## Install XMR-Node-Proxy
Lets now install XMR-Node-Proxy, again, using a screen session, in case we loose the SSH connection:
1. SSH into the server, and run the following:
```
screen -S Install
CURUSER=$(whoami)
sudo apt-get -y update
sudo DEBIAN_FRONTEND=noninteractive apt-get -y upgrade
sudo DEBIAN_FRONTEND=noninteractive apt-get -y install git curl make g++ python-virtualenv libboost-dev libboost-system-dev libboost-date-time-dev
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
configure using config.json
cd ~/xmr-node-proxy/
pm2 start proxy.js --name=proxy --log-date-format="YYYY-MM-DD HH:mm:ss:SSS Z"
pm2 save
exit
```
# Configuration
We will now configure the proxy for our needs.  We will use `nano` to edit the config file, but you can use which ever editor you prefer:
## Tidy up the Config file
1. SSH into the server, and run through the following steps:
   1. `nano xmr-node-proxy/config.json`.
      1. Remove all pool sections apart from the 1st one.
      1. Remove the coma from the 1 pool section that remains, so `},` becomes `}`.
      1. Remove all listening ports, apart from the 1st one.
      1. Remove the coma from the 1 listening port section that remains, so `},` becomes `}`.
You are now left with a simple config.
## Let now configure this for our needs
1. Continuing in the SSH session, run through the following steps:
   1. `pools` section:
      1. `hostname` - This is the pool url for where you will be mining.
      1. `port` - This is the pool port for the Pool.
      1. `ssl` - Set this to `true` if you are using an SSL Port, else leave it as `false`.
      1. `username` - This is your wallet address.
      1. `password` - This is your Worker name, typically WORKER:EMAIL@DOMAIN.COM.
   1. `listeningPorts` section:
      1. `port` - Set this to whatever free port you want to use for your miners to connect to your proxy.
      1. `ssl` - Set this to either `true` or `false`, depending on your needs.
      1. `diff` - You can customise the difficulty for your miners, but the default is acceptable.
## Save the changes
1. Continuing in the SSH session, run through the following steps:
   1. `CTRL-X`.
   1. `y`.
   1. Press Enter.
## Example config file
Here is our example config.json:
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
      "algo": "rx/0",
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
  "keepOfflineMiners": 0,
  "refreshTime": 30,
  "theme": "light",
  "coinSettings": {
    "xmr":{
      "minDiff": 1,
      "maxDiff": 10000000,
      "shareTargetTime": 30
    }
  }
}
```
# Run the Proxy
We will now restart the proxy so it loads our configuration.
1. Continuing in the SSH session, run through the following steps:
   1. `pm2 restart proxy --update-env`.
# Monitoring the Proxy
The proxy has a live log monitor, accessible via the console, and it also has a web stats page showing connected miner stats.
* Continuing in the SSH session, to opening up log monitor:
  * `pm2 log` - This will show you a live auto-scrolling log.  Use `CTRL-C` to exit out of log monitor.
* Web stats are available at `http://PROXYHOSTNAME_OR_IPDDRESS:8081/`.