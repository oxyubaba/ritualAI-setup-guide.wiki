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

```
current version git version 2.25.1
```

## 3. Install Docker Engine
Official docker installation guide: [Install Docker in Ubuntu](https://docs.docker.com/engine/install/ubuntu/) 
```
#Add Docker's official GPG key: 
sudo apt-get update 
sudo apt-get install ca-certificates curl 
sudo install -m 0755 -d /etc/apt/keyrings 
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc 
sudo chmod a+r /etc/apt/keyrings/docker.asc  

# Add the repository to Apt sources: 

echo \   "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \   $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \   sudo tee /etc/apt/sources.list.d/docker.list > /dev/null sudo apt-get update
```

### Install the Docker packages

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

```
docker --version
```
<img width="272" alt="Screenshot 2024-05-27 at 1 29 33 PM" src="https://github.com/oxyubaba/ritualAI-setup-guide/assets/49082764/ed2bc297-6c34-47a3-94a4-254dbe121266">




### Install Docker compose
 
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

<img width="261" alt="Screenshot 2024-05-27 at 12 09 41 PM" src="https://github.com/oxyubaba/ritualAI-setup-guide/assets/49082764/7cec6a7e-a6d5-49e0-8af6-e2c0e676ae15">

### Install docker Buildx (optional)
If you see any errors building docker images with buildx

Download latest buildx version from [Gitgub releases](https://github.com/docker/buildx/releases)
```
wget https://github.com/docker/buildx/releases/download/v0.14.1/buildx-v0.14.1.linux-amd64
```

```
chmod a+x buildx-v0.14.1.linux-amd64
```

```
mv buildx-v0.14.1.linux-amd64 ~/.docker/cli-plugins/docker-buildx
```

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

```
cd projects/hello-world/container
```
```
nano Dockerfile
```
Add 
```
RUN chmod +x /install.sh
```
after line
```
ADD --chmod=755 https://astral.sh/uv/install.sh /install.sh
```
<img width="904" alt="Screenshot 2024-05-27 at 12 19 18 PM" src="https://github.com/oxyubaba/ritualAI-setup-guide/assets/49082764/48012f2f-43cd-48e6-94ad-6bc05d995064">


Make sure you are in repo directory and run
```
make build-container project=hello-world
```

After build is succeeded, run 
```
make deploy-container project=hello-world
```

Open new terminal and check if images are running 
```
docker ps
``` 
<img width="1148" alt="Screenshot 2024-05-27 at 1 40 06 PM" src="https://github.com/oxyubaba/ritualAI-setup-guide/assets/49082764/c83b689d-d91a-43b0-a56f-fce6372b9565">


Optional: 
You can detached previous screen from session use Ctrl + A, then D

List all sessions ```screen -ls```

Reattach session ```screen -x <screen_id>```

Terminate session use Ctrl + D


## 6. Update configuration json file

Navigate to root deploy folder
```
cd ~/infernet-container-starter/deploy
```
Check if config.json was created from previous deployment, if yes do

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
Note: Deposit a small amount of ETH to enable transactions on the network, and retrieve private key from your wallet (Metamask or etc.)

```
"private_key": "0x.......
````
Important!!! Do not forget 0x prefix for your private key, otherwise you will get this error 
```
ValueError: Private key must be 0x-prefixed
```

### 4. Add snapshot_sync

```
"snapshot_sync": {
  "sleep": 5,
  "batch_size": 100
},
```

Sample config.json
```
{
  "log_path": "infernet_node.log",
  "server": {
    "port": 4000
  },
  "chain": {
    "enabled": true,
    "trail_head_blocks": 0,
    "rpc_url": "<UPDATE_WITH_RPC_URL>",
    "coordinator_address": "<UPDATE_HERE_WITH_COORDINATOR_ADDRESS",
    "wallet": {
      "max_gas_limit": 4000000,
      "private_key": "<UPDATE_WITH_YOUR_PRIVATE_KEY>"
    }
  },
  "startup_wait": 1.0,
  "docker": {
    "username": "your-username",
    "password": ""
  },
  "redis": {
    "host": "redis",
    "port": 6379
  },
    "snapshot_sync": {
    "sleep": 5,
    "batch_size": 100
  },
  "forward_stats": true,
  "containers": [.....]
}
```

### 5. Update Makefile in `hello-world` project


```
nano ~/infernet-container-starter/projects/hello-world/contracts/Makefile
```
Update `sender` with your wallet private key
Update `rpc_url`

Sample of Makefile 
```
# phony targets are targets that don't actually create a file
.phony: deploy

# anvil's third default address
sender := <UPDATE with your private_key>
RPC_URL := <UPDATE RPC>

# deploying the contract
deploy:
        @PRIVATE_KEY=$(sender) forge script script/Deploy.s.sol:Deploy --broadcast --rpc-url $(RPC_URL)

# calling sayGM()
call-contract:
        @PRIVATE_KEY=$(sender) forge script script/CallContract.s.sol:CallContract --broadcast --rpc-url $(RPC_URL)
```

### 6. Update Deployment script

```
nano ~/infernet-container-starter/projects/hello-world/contracts/script/Deploy.s.sol
```

Update address coordinator to `0x8D871Ef2826ac9001fB2e33fDD6379b6aaBF449c`
<img width="1133" alt="Screenshot 2024-05-27 at 2 16 33 PM" src="https://github.com/oxyubaba/ritualAI-setup-guide/assets/49082764/e0aa81a6-4f5f-4ef3-bc3a-3893eb681da4">

### 7. Restart Docker containers with new changes 
```
docker restart anvil-node
```
```
docker restart hello-world
```
```
docker restart deploy-node-1
```
```
docker restart deploy-fluentbit-1
```
```
docker restart deploy-redis-1
```

Verify that all containers are running again 
```
docker ps
```

Check for any error on restarted container with docker logs -f <container_name>
```
docker logs -f deploy-node-1
```

Check in logs that your rpc and wallet information was updated 

## Enable Web3 on-chain Subscriptions 

