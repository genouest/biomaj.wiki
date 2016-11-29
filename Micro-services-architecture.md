# Micro services

## About

This feature is under development and not yet available in current release.
This page explains expected architecture.

Biomaj was a monolithic application. Goal is to split the application in multiple specialized components.
Once split, Biomaj will still be usable/callable in monolithic mode for single server/local user usage.
However, if deployed in micro service mode, all components can be scaled independently to face the load/updates.

For example, it is possible to launch 3 instances of the download component to handle, at maximum 3 parrallel downloads, whatever the number of banks being updated at the same time. All updates will share the same download components, and waiting downloads will simply be queued and dispatched to the components. At any time, components can be scaled up or down with automatic registration.

Biomaj client can also request update/status etc.. from a remote server with his credentials. 


## Architecture

[https://drive.google.com/open?id=0B-1RyLsumsUwWHZnMVhhRFdscUk](https://drive.google.com/open?id=0B-1RyLsumsUwWHZnMVhhRFdscUk)

## Deploying

Micro services can be deployed on one or many servers. each component is deployed and configured independantly.

Install biomaj-cli python package on server that will execute biomaj commands once BioMAJ is deployed

    pip install biomaj-cli

## Directory structure

Microservices provide BioMAJ with pre-configuration. It expects the following directory struture under biomaj directory:

    biomaj |
           -> conf
           -> lock
           -> data
           -> cache
           -> process


## With Docker

### Requirements

You need Docker and docker-compose.
To deploy on multiple servers, you should use swarm to dispatch services on multiple nodes.
On multi-node configuration, biomaj-docker directory should be accessible on all nodes, as well as biomaj conf and data directory.

### Deploy

To ease the install, you can configure BIOMAJ_DIR (see below) to be a subdirectory of biomaj-docker cloned repository

    cd path_to_biomaj_install_dir
    git clone https://github.com/genouest/biomaj-docker
    cd biomaj-docker
    # edit .env file, replace path_to_biomaj_dir to location where biomaj config and data will be installed
    # path_to_biomaj_dir must be shared/accessible on all biomaj instances
    echo "BIOMAJ_DIR=path_to_biomaj_dir" > .env
    # Start services
    docker-compose up -d 


Services will start with default configuration. docker-compose.yml can be updated to add other volumes, default ports etc...

By default, databases and other services will use BIOMAJ_DIR subdirectories for persistence. If services are restarted, they will use those directories. Location can be updated in docker-compose.yml file.

biomaj-cli must use biomaj-public-proxy as endpoint (port 5000 by default)

## From sources



## Create users

