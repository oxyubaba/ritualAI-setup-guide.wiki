Official documentation:[Ritual AI QuickStart](https://docs.ritual.net/infernet/node/quickstart)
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
```sudo apt -q update```
### 2. Install packages
```sudo apt -qy install curl git jq lz4 build-essential screen```

```git --version```

## 3. Install docker 
```sudo apt install docker.io```

```docker --version```
<show version>

Install docker compose
 
```sudo curl -L "https://github.com/docker/compose/releases/download/v2.27.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose```

or check latest [release](https://github.com/docker/compose/releases)

Change docker compose directory permissions

```sudo chmod +x /usr/local/bin/docker-compose```

Check docker compose version
```docker-compose --version```

<show version>

## 3. Clone inferne-container-starter repo

```git clone https://github.com/ritual-net/infernet-container-starter```

Navigate to the starter repo
```cd infernet-container-starter```




