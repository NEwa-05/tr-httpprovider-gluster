# Traefik auto configuration with HTTP provider and GlusterFS storage

This repository regroup testing configuration to validate the behavior of Traefik when using the HTTP provider when configuration files are stored in GlusterFS.
GlusterFS is not implemented with iNotify when event happen on the volume, Traefik file provider isn't able to reconfigurer itself when there is a file change.
HTTP provider may solve this issue, the configurations and example in this repository will help validate this assumption.

## Setup

- 3 Swarm nodes (ubuntu 24.04, dockerce): 1 manager, 2 workers
- 1 global volume managed by GlusterFS shared from each nodes
- Traefik deployed on the manager node
- certs, and dynamic file configuration in the GlusterFS volume
- an HTTP server running in Swarm that present each files
- a whoami app running in Swarm

## Node Configuration

### On each nodes

```shell
export NODE1_IP=172.27.0.80
export NODE2_IP=172.27.2.149
export NODE3_IP=172.27.1.90
sudo apt remove -y $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc | cut -f1)
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin glusterfs-server glusterfs-client
sudo systemctl enable docker
sudo systemctl enable glusterd
sudo systemctl start docker
sudo systemctl start glusterd
echo ';' | sudo sfdisk /dev/nvme1n1
sudo mkfs.xfs /dev/nvme1n1p1
sudo gluster peer probe ${NODE1_IP}
sudo gluster peer probe ${NODE2_IP}
sudo gluster peer probe ${NODE3_IP}
sudo mkdir /mnt/glusterfs
sudo tee -a /etc/fstab <<EOF
/dev/nvme1n1p1 /mnt/glusterfs xfs defaults 0 0
EOF
sudo systemctl daemon-reload
sudo mount -a
sudo gluster volume create glustervol01 replica 3 \
${NODE1_IP}:/mnt/glusterfs/brick01 \
${NODE2_IP}:/mnt/glusterfs/brick01 \
${NODE3_IP}:/mnt/glusterfs/brick01
sudo gluster volume start glustervol01
sudo tee -a /etc/fstab <<EOF
localhost:/glustervol01 /opt glusterfs defaults,_netdev 0 0
EOF
sudo systemctl daemon-reload
sudo mount -a
sudo usermod -a -G docker ubuntu
```

### On Swarm manager node

```shell
sudo docker swarm init --advertise-addr ${NODE1_IP}
```

### On Swarm worker nodes

```shell
sudo docker swarm join --token ${SWARM_TOKEN} ${NODE1_IP}:2377
```

## Deploy on Swarm

### Connect your to Swarm API

```shell
export DOCKER_HOST=ssh://ubuntu@${SWMMANAGER_ADDR}
```

### Create file tree

```shell
ssh ubuntu@${SWMMANAGER_ADDR} sudo mkdir -p /opt/traefik/logs
ssh ubuntu@${SWMMANAGER_ADDR} sudo chown -R ubuntu:ubuntu /opt/traefik
scp -r traefik/dynamic/* ubuntu@${SWMMANAGER_ADDR}:/opt/traefik/dynamic
scp traefik/traefikv3.toml ubuntu@${SWMMANAGER_ADDR}:/opt/traefik/traefikv3.toml
```

### create traefik network

```shell
docker network create -d overlay traefik
```

### Deploy Web server

```shell
docker stack deploy -c web-server/web.yaml web --detach=false
```

### deploy Traefik

```shell
docker stack deploy -c traefik/traefik.yaml traefik --detach=false
```

### deploy whomai

```shell
docker stack deploy -c whoami/whoami.yaml whoami --detach=false
```
