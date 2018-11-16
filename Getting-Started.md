---
layout: page
title: Getting Started
---

This document will help you get started with PowerAuth in just couple minutes, using deployment in [Docker](https://docs.docker.com).

## Prerequisites

- **Docker.** (version 17.3.1+) Obviously, you need Docker to use our Docker images. :-) Docker is easy to install, follow the [official documentation](https://docs.docker.com/engine/getstarted/step_one/).
- **Docker Compose.** (version 1.11.2+) Compose is an extension to Docker that simplifies container image deployment and configuration management.
- **Unix-based operating system.** While our software can run in Windows as well, we optimized our scripts for Linux / Unix environment. We proudly build all our packages on Mac OS X.

## Step By Step Start

To install PowerAuth 2.0 stack in your Docker instance, perform following steps.

There are two possible scenarios described below you can choose from:
- Get basic PowerAuth Docker images which include PowerAuth Server and PowerAuth Push Server
- Get the whole PowerAuth stack Docker images which also include PowerAuth Web Flow

### 1. Download

First, clone the repository with Docker related files:

```sh
$ git clone https://github.com/wultra/powerauth-docker.git
```

### 2. Download Docker Images

Launch following command to obtain latest versions of PowerAuth Docker images:
```
docker pull powerauth/server
docker pull powerauth/push-server
docker pull powerauth/server-mysql
docker pull powerauth/push-mysql
```

In case you want to download the whole PowerAuth stack including Web Flow, add:
```
docker pull powerauth/webflow
docker pull powerauth/nextstep
docker pull powerauth/data-adapter
docker pull powerauth/webflow-mysql
```

### 3. Configure

If you don't do anything with the configuration, everything will just work on your local machine. However if you need to change the Docker images, see: [Building Docker Images](./Building-Docker-Images).

### 4. Run

Run Docker Compose in the root folder where you cloned project `powerauth-docker` from git:

Note that by default, MySQL images are mounted to `/var/lib/powerauth/**` path, that does not have to be accessible. To customize MySQL instance in containers (root password, host folder mapping), you can change the related environment variables in `.env` file. You can always override these variables while launching `docker-compose up` command as well, for example (to use volatile `/tmp/powerauth/**` folders):

```sh
POWERAUTH_MYSQL_PATH=/tmp/powerauth/mysql \
POWERAUTH_PUSH_MYSQL_PATH=/tmp/powerauth/mysql-push \
docker-compose up -d
```

In case you want to run the whole PowerAuth stack including Web Flow, use:

```sh
POWERAUTH_MYSQL_PATH=/tmp/powerauth/mysql \
POWERAUTH_PUSH_MYSQL_PATH=/tmp/powerauth/mysql-push \
POWERAUTH_WEBFLOW_MYSQL_PATH=/tmp/powerauth/mysql-webflow \
docker-compose -f docker-compose-pa-all.yml up -d 
```

Note that running whole PowerAuth stack will require at least 8 GB of RAM memory available for Docker.

## License

All sources are licensed using Apache 2.0 license, you can use them with no restriction. If you are using PowerAuth 2.0, please let us know. We will be happy to share and promote your project.
