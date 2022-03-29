# Docker Swarm Setup

## Initialization

Docker swarm can be initialized using the following command:

```bash
docker swarm init
```

Do not worry about the join token and command that in the output. That token can always be retrieved using `docker swarm join-token manager` or `docker swarm join-token worker` depending on whether you want to join a manager or a worker.

## Copy Project Code

The project code contains a collection of docker-compose YML manifest files that makes docker swarm deployments easy. Recommend using a USB to copy the files into the `/home/pi/` directory. The folder structure should be as below.

```
ParticleCounter
 ┣ app
 ┣ utility
 ┃ ┣ docker-compose.registry.yml
 ┃ ┣ Particle Counter.postman_collection.json
 ┃ ┗ portainer-agent-stack.yml
 ┣ .dockerignore
 ┣ .env.template
 ┣ .gitignore
 ┣ amd64.Dockerfile
 ┣ app.py
 ┣ arm32v7.Dockerfile
 ┣ CHANGELOG.md
 ┣ docker-compose.amd64.build.yml
 ┣ docker-compose.arm32v7.build.yml
 ┣ docker-compose.yml
 ┣ README.md
 ┗ requirements.txt
```

## Registry

Because the Raspberry Pis will be operating in a disconnected manner (from the internet), all images need to be hosted locally. Recommend using an image registry that can be reached from all Raspberry Pis within the swarm.

#### Docker Compose Manifest

The goal is to deploy a custom registry server on port `5001` on the current Raspberry Pi unit. Take a look at `utility/docker-compose.registry.yml` while is the docker-compose YML manifest for doing so.

The manifest contains a `constraint`: `'node.hostname == raspberrypi114'`. You will need to change this to match the hostname of the current Raspberry Pi unit. The host `raspberrypi114` is associated with IP address `192.168.1.114`. This constraint is to make sure that the registry is on `192.168.1.114`.

You may also want to change the hostname to something unique if it is currently called `raspberrypi`. Use `sudo raspi-config` to change or check the hostname.

#### Docker Swarm Deployment

Once you have made the necessary modifications to `utility/docker-compose.registry.yml`, you can deploy it to the docker swarm with the following command:

```bash
# Deploy the YML manifest to docker swarm and call the stack 'registry'
docker stack deploy -c utility/docker-compose.registry.yml registry
```

#### Insecure Registry Configuration

By default, docker will try to communicate with the registry using HTTPS. However, the registry is setup to communicate only on HTTP.

```bash
# Edit the docker daemon.json file, will create file if it doesn't already exist
sudo nano /etc/docker/daemon.json
```

```json
{
  "insecure-registries" : ["192.168.1.114:5001"]
}
```

> Note: In the example above, the registry is deployed to `192.168.1.114` on port `5001`. IP address is used because the Raspberry Pi network does not have DNS. You should change the comma-delimited list if the registry is at a different address. You can also have multiple entries for different registries.

> Note: This same configuration need to be in all Raspberry Pis that are trying to connect with this registry or else the connection will be rejected.

## Portainer CE

Portainer is a web interface for managing the docker environment.

Deploy portainer using the following command:

```bash
docker stack deploy -c utility/portainer-agent-stack.yml portainer
```

Go to the following address:

```
http://localhost:9000/
http://192.168.1.x:9000/
```

When you launch the webpage the first time, create a new administrator username and password.

## Add Additional Docker Nodes

If you want to add additional Raspberry Pi docker nodes to the existing swarm, use the following commands depending on whether you want the additional nodes to be a `manager` or a `worker`.

```bash
docker swarm join-token manager
docker swarm join-token worker
```

Copy the output and run the command including the token on the new node. Recommend using an SSH session to make copying the command to a different Raspberry Pi easier.
