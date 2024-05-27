Official documentation: [Ritual AI QuickStart](https://docs.ritual.net/infernet/node/quickstart)
## 1.Select a VPS server
Choose a VPS server that meets the specified requirements 
Machines with enhanced memory are preferred. 



![Screenshot 2024-05-26 at 11 40 31 PM](https://github.com/oxyubaba/ritualAI-setup-guide/assets/49082764/cf2a4d61-1852-4774-b38a-6cb2efc0dc78)

Choose Ubuntu 22.04

picture here

SSH to your server
```ssh root@<server_ip>```

picture here

## 2.Install dependencies 
### 1. Update packages
```
sudo apt -q update
```
### 2. Install packages
```
sudo apt -qy install curl git jq lz4 build-essential screen
```

```
git --version
```

## 3. Install docker 
```
sudo apt install docker.io
```

```
docker --version
```
<show version>

Install docker compose
 
```
sudo curl -L "https://github.com/docker/compose/releases/download/v2.27.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

or check latest [release](https://github.com/docker/compose/releases)

Change docker compose directory permissions

```
sudo chmod +x /usr/local/bin/docker-compose
```

Check docker compose version
```
docker-compose --version
```

<show version>

## 4. Clone infernet-container-starter repo

```
git clone https://github.com/ritual-net/infernet-container-starter
```

Navigate to the starter repo
```
cd infernet-container-starter
```

## 5. Build and Run hello-world container

To keep your Docker container running even if you lose your VPS connection, initiate a new screen session named "ritual" (or any preferred name) using the following command:

```
screen -S ritual
```

Make sure you are in repo directory and run
```
make build-container project=hello-world
```

After build is succeeded, run 
```
make deploy-container project=hello-world
```

Check if images are running 
```
docker ps
``` 

Detached screen from session use Ctrl + A, then D

List all sessions ```screen -ls```

Reattach session ```screen -x <screen_id>```

Terminate session use Ctrl + D

## 6. Update configurationn

Navigate to root deploy folder
```
cd deploy
```

```
nano config.json
```

### 1. Update RPC URL
``` 
"rpc_url": "<update here>"
```

You can choose either [Base](https://base.org/) network or [Ethereum Mainnet](https://ethereum.org/). 
See a list of RPCs available [here](https://chainlist.org/)

You can also set you rpc with Alchemy. [Check this article how to set RPC](https://www.alchemy.com/overviews/rpc-node) 

Example for base network

```
rpc_url: "https://base-rpc.publicnode.com/"
```

### 2. Update Coordinator Address 
Base: [0x8D871Ef2826ac9001fB2e33fDD6379b6aaBF449c](https://basescan.org/address/0x8d871ef2826ac9001fb2e33fdd6379b6aabf449c)

Ethereum Mainnet: [0xa612fca4652ef94ae3d0e0aefedb1932c5f1b61d](https://etherscan.io/address/0xa612fca4652ef94ae3d0e0aefedb1932c5f1b61d)

Example for Base

```
"coordinator_address": "0x8D871Ef2826ac9001fB2e33fDD6379b6aaBF449c",
```

### 3. Update Private Key
Note: Deposit a small amount of ETH to enable transactions on the network

```
"private_key": "Ox.......
````

### 4. Add snapshot_sync

```
"snapshot_sync": {
  "sleep": 5,
  "batch_size": 100
},
```

### 5. Update container id 
Rename `hello-word` container id to avoid duplicates with other nodes
Example of configuration file 
<picture>

