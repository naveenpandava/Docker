The different stages of the docker container from the start of creating it to its end are called the docker container life cycle. 
The most important stages are:
•	Created: This is the state where the container has just been created new but not started yet.
•	Running: In this state, the container would be running with all its associated processes.
•	Paused: This state happens when the running container has been paused.
•	Stopped: This state happens when the running container has been stopped.
•	Deleted: In this, the container is in a dead state.


Below is a **clear, interview-ready explanation** of **Container vs Image lifecycle**, with a side-by-side comparison and lifecycle flows.

![Image](https://academy.jahia.com/files/live/sites/academy/files/documentation/jahia-docker/image1.jpg)

![Image](https://i.sstatic.net/7GLcJ.png)

![Image](https://miro.medium.com/0%2A3_uIz_YMiyZxMwKn)

---

## Container vs Image Lifecycle (in **Docker**)

### What is a Docker Image?

A **Docker image** is a **read-only template** that contains:

* Application code
* Runtime
* Libraries
* Dependencies

Images are used to **create containers**.

---

### What is a Docker Container?

A **Docker container** is a **running (or stopped) instance of an image** with:

* A writable layer
* Process execution
* Runtime state

---

## Docker Image Lifecycle

### Stages of an Image

1️⃣ **Build**

* Created using a `Dockerfile`

```bash id="7ffz3u"
docker build -t myimage .
```

---

2️⃣ **Tagged**

* Given a name and version

```bash id="8cp9ax"
docker tag myimage myrepo/myimage:v1
```

---

3️⃣ **Stored**

* Saved locally or in a registry

```bash id="yq60q0"
docker images
```

---

4️⃣ **Pushed / Pulled**

* Shared via registries like **Docker Hub**

```bash id="2d6x6p"
docker push myrepo/myimage:v1
docker pull myrepo/myimage:v1
```

---

5️⃣ **Deleted**

* Removed when no longer needed

```bash id="s7dvg2"
docker rmi myimage
```

📌 Images are **immutable** (unchangeable).

---

## Docker Container Lifecycle

### Stages of a Container

1️⃣ **Created**

* Container filesystem and metadata created

```bash id="btgpcn"
docker create myimage
```

---

2️⃣ **Running**

* Main process (PID 1) is running

```bash id="v0z51p"
docker run myimage
```

---

3️⃣ **Paused**

* Processes temporarily frozen

```bash id="vukp16"
docker pause mycontainer
```

---

4️⃣ **Stopped**

* Main process exited

```bash id="7rwe7o"
docker stop mycontainer
```

---

5️⃣ **Removed**

* Container deleted permanently

```bash id="6yy7ri"
docker rm mycontainer
```

---

## Lifecycle Flow Comparison

### Image Lifecycle

```id="k19n1x"
Dockerfile → Build → Tag → Store → Push/Pull → Delete
```

### Container Lifecycle

```id="9py2o3"
Image → Create → Run → Pause → Stop → Remove
```

---

## Key Differences (Interview Table)

| Aspect             | Image      | Container        |
| ------------------ | ---------- | ---------------- |
| Nature             | Read-only  | Read-write       |
| Mutability         | Immutable  | Ephemeral        |
| Purpose            | Blueprint  | Runtime instance |
| Can run processes? | ❌ No       | ✅ Yes            |
| Can be paused?     | ❌ No       | ✅ Yes            |
| Created from       | Dockerfile | Image            |
| Persistence        | Stored     | Temporary        |

---

## Important Interview Points 🚨

✔ Multiple containers can run from **one image**
✔ Deleting a container **does not delete the image**
✔ Data inside containers is lost unless stored in **volumes**
✔ Images are cached and reused; containers are disposable

---

## One-Paragraph Interview Answer

> A Docker image is an immutable, read-only template built from a Dockerfile, while a container is a runtime instance of that image with a writable layer. Image lifecycle includes build, tag, store, push, and delete, whereas container lifecycle includes create, run, pause, stop, and remove.

---

## One-Line Interview Answer

> An image is the blueprint; a container is the running instance of that blueprint.
