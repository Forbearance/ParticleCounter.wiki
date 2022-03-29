# Particle Counter

This wiki provides the steps to setup Raspberry Pi 3B/B+ and to deploy the Python Flask application.

## Raspberry Pi Setup

First step is to configure a Raspberry Pi to be able to run docker and docker swarm. You can optionally install some additional useful software as discussed in the [Raspberry Pi Setup](raspberry-pi-setup.md) page.

## Docker Swarm Setup

Second setup is to setup the docker swarm along with some utility services such as registry and portainer in the [Docker Swarm Setup](docker-swarm-setup.md) page.

## Application Build and Deployment

Last step is to build the Python Flask application into an image and then deploy that image on docker swarm using directions on the [Application Deployment](application-deployment.md) page.