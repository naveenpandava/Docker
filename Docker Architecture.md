Below is a **clean, simplified, README-ready rewrite** of your content.
I’ve **restructured**, **removed repetition**, and kept it **short and clear**, while preserving all **important concepts**.

---

# Docker Architecture

![Image](https://assets.bytebytego.com/diagrams/0414-how-does-docker-work.png)

![Image](https://nickjanetakis.com/assets/blog/docker-client-host-registry-fc0858b5191e042ce19437fd6b52ba214d1e429bf646374f633598ebaac1a4ab.jpg)

![Image](https://raw.githubusercontent.com/collabnix/dockerlabs/master/beginners/images/comp_client_server.jpg)

Docker follows a **client–server architecture**, where different components work together to build, run, and manage containers.

---

## Client–Server Architecture

In **Docker**, the **Docker client** communicates with the **Docker daemon**, which performs the actual work such as building images and running containers.

* Client and daemon can run on the **same system** or **different systems**
* Communication happens via a **REST API**
* Uses **UNIX sockets** or **network interfaces**
* Docker Compose is another client used to manage **multi-container applications**

---

## Core Docker Components

### Docker Daemon (`dockerd`)

* Runs in the background
* Listens for Docker API requests
* Manages Docker objects:

  * Images
  * Containers
  * Networks
  * Volumes
* Can communicate with other daemons (for services and orchestration)

---

### Docker Client (`docker`)

* Primary interface for users
* Sends commands like `docker run`, `docker build`, `docker pull` to the daemon
* Uses Docker API
* Can connect to **multiple Docker daemons**

---

### Docker Desktop

* Easy-to-install application for **Windows, macOS, and Linux**
* Includes:

  * Docker daemon
  * Docker CLI
  * Docker Compose
  * Kubernetes
  * Credential helpers

Ideal for local development.

---

### Docker Registry

* Stores Docker images
* Default public registry: **Docker Hub**
* Supports private registries

Common commands:

```bash
docker pull image_name
docker push image_name
```

---

## Docker Objects

Docker works with several objects. The most important are **images** and **containers**.

---

### Docker Images

* Read-only templates used to create containers
* Contain:

  * Application code
  * Dependencies
  * Runtime and libraries
* Built using a **Dockerfile**
* Each Dockerfile instruction creates a **layer**
* Only changed layers are rebuilt (layer caching)

Images are:

* Lightweight
* Immutable
* Reusable

---

### Docker Containers

* Runtime instances of Docker images
* Include a writable layer on top of the image
* Can be:

  * Created
  * Started
  * Stopped
  * Removed

Key points:

* Containers share the **host OS kernel**
* Provide isolated execution environments
* Changes inside a container are lost unless stored in **volumes**
* Designed to remove infrastructure dependency

---

### Dockerfile

* A plain text file
* Contains instructions to build an image
* Defines:

  * Base image
  * Dependencies
  * Commands to run

---

## Example: `docker run` Command

```bash
docker run -it ubuntu /bin/bash
```

### What happens internally:

1. Docker checks for the `ubuntu` image locally
2. If not found, it pulls it from the registry
3. A new container is created
4. A writable filesystem layer is added
5. A network interface and IP address are assigned
6. The container starts and runs `/bin/bash`
7. On `exit`, the container stops but is not removed

---

## Key Takeaways

* Docker uses **client–server architecture**
* Images are **blueprints**, containers are **runtime instances**
* Registries store and distribute images
* Containers are lightweight, portable, and isolated

---

### One-Line Summary

> Docker uses a client–server architecture to build, distribute, and run containerized applications using images and containers.

