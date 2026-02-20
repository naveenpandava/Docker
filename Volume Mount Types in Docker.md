Docker provides **three main types of volume mount mechanisms** to store and manage data outside a container’s writable layer. Each type serves different use cases.

![Image](https://docs.docker.com/engine/storage/images/volumes-shared-storage.webp)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1150/1%2A8UoYgv2tqKVVZU93ZVoDCw.png)

![Image](https://docker-docs.uclv.cu/storage/images/types-of-mounts-tmpfs.png)

![Image](https://miro.medium.com/1%2AdM1V7RbIMKdGD8SLXE4f1w.jpeg)

---

## Volume Mount Types in **Docker**

### 1. **Volumes (Docker-managed volumes)**

* **Stored:** Managed by Docker in a dedicated directory on the host
* **Best for:** Production workloads, persistent data
* **Advantages:**

  * Portable and easy to back up
  * Managed lifecycle (create, inspect, remove)
  * Can be shared across multiple containers
* **Example use cases:** Databases, application data

**Key points:**

* Decoupled from host directory structure
* Works well with Docker Swarm and Kubernetes

---

### 2. **Bind Mounts**

* **Stored:** Any file or directory on the host system
* **Best for:** Development, local testing
* **Advantages:**

  * Direct access to host files
  * Instant file updates inside the container
* **Disadvantages:**

  * Less portable
  * Tightly coupled to host filesystem structure
* **Example use cases:** Source code mounting, configuration files

**Key points:**

* Host path must exist
* Host changes immediately reflect inside the container

---

### 3. **tmpfs Mounts**

* **Stored:** In host memory (RAM only)
* **Best for:** Temporary, sensitive data
* **Advantages:**

  * Very fast
  * Data disappears when container stops
  * Not written to disk
* **Disadvantages:**

  * Limited by available memory
* **Example use cases:** Secrets, session data, caches

**Key points:**

* Linux-only
* No persistence by design

---

## Quick Comparison

| Mount Type  | Data Persistence | Performance | Typical Use Case               |
| ----------- | ---------------- | ----------- | ------------------------------ |
| Volumes     | ✅ Persistent     | High        | Databases, production apps     |
| Bind Mounts | ✅ Persistent     | High        | Development, live code editing |
| tmpfs       | ❌ Temporary      | Very High   | Secrets, temporary files       |

---

### Summary

* **Use volumes** for reliable, portable, production-safe storage
* **Use bind mounts** for development and debugging
* **Use tmpfs mounts** when you need speed and security without persistence


Docker CLI Examples (-v vs --mount)

Docker supports two syntaxes to mount storage into containers.

1. Docker Volumes (Recommended for production)
Using --mount (preferred, explicit)
docker run -d \
  --name mydb \
  --mount source=dbdata,target=/var/lib/mysql \
  mysql:8
Using -v (shorter, older syntax)
docker run -d \
  -v dbdata:/var/lib/mysql \
  mysql:8

✔ Docker creates and manages the volume
✔ Data persists even if the container is removed

2. Bind Mounts (Common in development)
Using --mount
docker run -d \
  --name myapp \
  --mount type=bind,source=/home/user/app,target=/app \
  node:18
Using -v
docker run -d \
  -v /home/user/app:/app \
  node:18

✔ Live sync between host and container
❌ Depends on host directory structure

3. tmpfs Mounts (Memory-only storage)
docker run -d \
  --name temp-container \
  --mount type=tmpfs,target=/cache \
  nginx

✔ Fast, secure
❌ Data is lost when container stops

-v vs --mount (Quick Rule)
Option	Recommendation
-v	Quick tests, legacy scripts
--mount	Production, clarity, automation

👉 Best practice: Use --mount for readability and fewer mistakes.