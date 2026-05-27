# Traefik auto configuration with HTTP provider and GlusterFS storage

This repository regroup testing configuration to validate the behavior of Traefik when using the HTTP provider when configuration files are stored in GlusterFS.
GlusterFS is not implemented with iNotify when event happen on the volume, Traefik file provider isn't able to reconfigurer itself when there is a file change.
HTTP provider may solve this issue, the configurations and example in this repository will help validate this assumption.

## Setup

- 3 Swarm nodes: 1 manager, 2 workers
- 1 global volume managed by GlusterFS shared from each nodes
- Traefik deployed on the manager node
- certs, and dynamic file configuration in the GlusterFS volume
- an HTTP server running in Swarm that present each files
- a whoami app running in Swarm
