# Docker — From Containers to Your First Image

This guide goes in order: the idea behind containers, installing Docker, running other people's containers, then building and running your own. Type every command yourself and compare the output with what is shown. All commands run **inside the Ubuntu VM** unless stated otherwise.

**By the end you will have:**

- Docker installed and verified on the VM
- Run, listed, stopped, entered, and removed containers
- Built a Flask web application into a Docker image and run it as a container
- Understood the Dockerfile line by line, including layers, caching, `CMD` versus `ENTRYPOINT`, and the build context

---

## Part 1: The Ideas

### What Docker is, and the problem it solves

Day 1 listed "works on my machine" as one of the core problems DevOps exists to solve: code runs on a developer's laptop and breaks on the server because the Python version, a library, or a configuration differs.

**Docker** solves this by packaging an application together with everything it needs to run (the language runtime, libraries, and configuration) into a single unit that behaves the same on a laptop, a test server, and a cloud machine. The unit is called a **container**. The machine only needs Docker installed; nothing else about the machine matters to the application.

### Virtualization and why it mattered

**Virtualization** means running several isolated computers on one physical machine. Software called a **hypervisor** divides the real hardware (CPU, memory, disk) among **virtual machines**, each with its own complete operating system. This is exactly what VirtualBox is doing for the Ubuntu VM used throughout this course.

Its significance was large:

- **Better use of hardware.** One server could replace many underused ones.
- **Isolation.** A crash or compromise inside one VM stays inside it.
- **Flexibility.** VMs can be copied, snapshotted, moved, and rebuilt quickly compared with physical machines.

Virtualization's weakness is weight. Every VM carries a full operating system with its own kernel, so a VM takes gigabytes of disk, a large share of memory, and a minute or more to boot, even to run a small application.

### Virtualization vs containerization

A container does not virtualize hardware. It runs as an ordinary process on the host's operating system, **sharing the host's kernel**, but isolated so that it sees only its own files, processes, and network.

| | Virtual machine | Container |
|---|---|---|
| What is virtualized | The hardware | The operating system's view of the machine |
| Operating system | A full guest OS and kernel per VM | Shares the host's kernel; carries only the application's files |
| Typical size | Gigabytes | Megabytes to a few hundred megabytes |
| Start-up time | Tens of seconds to minutes | Usually a second or less |
| Isolation | Strong (separate kernels) | Weaker (shared kernel), still good for most uses |
| How many fit on one host | Handfuls | Dozens to hundreds |
| Built with | A hypervisor (VirtualBox, VMware, Hyper-V) | A container engine (Docker) |

Neither replaces the other. In practice containers usually run *inside* VMs: this very setup is Docker (containers) running on an Ubuntu VM.

### How a container is isolated

Linux provides two features, and a container is essentially an ordinary process that uses both:

- **Namespaces** give a process its own private view of the system: its own process list (it sees itself as PID 1), its own network interfaces, its own filesystem mounts, its own hostname.
- **Control groups (cgroups)** limit how much CPU, memory, and disk bandwidth the process may consume.

This is why a container can start in under a second: no operating system boots. A process is started inside a fenced-off view of the machine. It is also why a container is not a "small VM." On a Windows or Mac laptop, Docker Desktop quietly runs a Linux VM, because containers need a Linux kernel to share.

### The vocabulary

| Term | Meaning |
|---|---|
| **Image** | A read-only template containing an application and everything it needs. Built once, used to create any number of containers. |
| **Container** | A running (or stopped) instance created from an image. |
| **Dockerfile** | A text file of instructions for building an image. |
| **Docker daemon (`dockerd`)** | The background service that does the real work: building images, running containers, managing networks and storage. |
| **Docker client (`docker`)** | The command-line tool you type. It sends requests to the daemon. |
| **Registry** | A server that stores and distributes images. **Docker Hub** (`hub.docker.com`) is the main public one. |
| **Repository** | A collection of related images in a registry, differing by tag (`nginx`, `python`). |
| **Tag** | A label for a version of an image: `python:3.12-slim` means repository `python`, tag `3.12-slim`. |
| **Layer** | One step of an image's construction, stored and reused separately (Part 5). |
| **Volume** | Storage that outlives a container (covered later). |
| **Build context** | The set of files the daemon can see during a build (Part 5). |
| **containerd and runc** | The lower-level components `dockerd` uses to actually create and run containers. |

A useful analogy: the Dockerfile is a recipe, the image is the prepared dish, and a container is one serving of it. A recipe produces one dish, and a dish can be served many times.

### How the pieces talk to each other

```
 docker CLI  ──▶  Docker daemon (dockerd)  ──▶  containerd ──▶ runc ──▶ container
 (client)         │                                                     (isolated process)
                  │ pulls / pushes images
                  ▼
              Registry (Docker Hub)
```

The client and daemon are separate programs. Typing `docker run ...` sends a request to the daemon over a local **Unix socket**, and the daemon does the work. (Part 6 explains what a socket is, and why it matters for permissions.)

### Docker Hub

`hub.docker.com` is where images live. It hosts **official images** (`nginx`, `python`, `ubuntu`, `postgres`), which are maintained and have no username prefix, and images that individuals and companies publish under their own name (`username/hello-docker`). Anyone can pull public images without an account; pushing your own requires one. Part 7 covers pushing.

---

## Part 2: Install Docker

Ubuntu can install Docker from its own repositories, but Docker's official repository supplies current builds. The setup has four stages.

### Step 2.1: Prerequisites

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
```

`ca-certificates` lets the machine verify HTTPS sites, and `curl` downloads files. Both are often already present, in which case apt says "already the newest version."

### Step 2.2: Add Docker's signing key

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

- `install -m 0755 -d` creates the directory with mode 755 (the permission notation from the `chmod` notes).
- `curl -fsSL` is four flags together: `-f` fail on HTTP errors, `-s` silent, `-S` still show errors, `-L` follow redirects. `-o` names the output file.
- The downloaded file is Docker's public GPG key. apt uses it to confirm that packages really come from Docker and were not altered. `chmod a+r` lets every user read it.

### Step 2.3: Add Docker's repository

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

This builds one line and saves it as a new apt source:

- `$(dpkg --print-architecture)` is command substitution and prints the CPU architecture (`amd64`).
- `$(. /etc/os-release && echo "$VERSION_CODENAME")` reads the release's codename (`resolute` for Ubuntu 26.04).
- `signed-by=...` ties this repository to the key from the previous step.
- `sudo tee` writes the line into the file as root. A plain `sudo echo ... > file` would fail, because the `>` redirection is performed by your own unprivileged shell, not by `sudo`. `> /dev/null` discards the copy `tee` would otherwise print.

```bash
sudo apt-get update
```

The output now includes lines beginning `Get:` from `download.docker.com`. That confirms the new repository is being read.

### Step 2.4: Install the packages

```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

| Package | What it is |
|---|---|
| `docker-ce` | The Docker Engine: the daemon |
| `docker-ce-cli` | The `docker` command |
| `containerd.io` | The container runtime the daemon uses |
| `docker-buildx-plugin` | The modern image builder |
| `docker-compose-plugin` | Adds `docker compose` for multi-container applications |

A message such as `debconf: unable to initialize frontend: Dialog` during the install is harmless. It only means the terminal window is too small for a menu, and apt falls back to plain text.

### Step 2.5: Allow your user to run Docker

```bash
sudo usermod -aG docker $USER
newgrp docker
```

The Docker daemon is reached through a socket file owned by root and the `docker` group. Without membership in that group, every Docker command needs `sudo`. `usermod -aG` appends your user to the group (the `-a` matters: `-G` alone would replace all your other groups, as in the Day 4 notes), and `$USER` expands to your username. Group changes normally apply at the next login, so `newgrp docker` starts a shell with the group active immediately.

One thing to understand about this: membership in the `docker` group is effectively equivalent to root access on the machine, because a container can be started with the whole host filesystem mounted into it. That is acceptable on a personal learning VM and something to restrict on shared servers.

### Step 2.6: Verify

```bash
docker run hello-world
```
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

The text it prints also describes what just happened, in four steps: the client contacted the daemon; the daemon pulled the `hello-world` image from Docker Hub (the first run prints "Unable to find image locally" before pulling); the daemon created a container from that image; and the daemon streamed the output back to the client. That one command exercised the whole architecture in Part 1.

```bash
docker --version
docker compose version
sudo systemctl status docker
docker ps
```
```
Docker version 29.10.2, build 57d3ebd
Docker Compose version v5.8.1
```

Reading the `systemctl status docker` output:

- `Loaded: ... enabled` means Docker starts automatically at boot (the `systemctl enable` idea from the Nginx notes).
- `Active: active (running)` means the daemon is up. Its main process is `dockerd`.
- `TriggeredBy: docker.socket` means systemd also listens on the Docker socket itself and can start the daemon the first time something connects to it.
- `docker ps` lists running containers, and prints only column headings because none are running.

Note that Compose is a plugin: the command is `docker compose` (with a space), not the older `docker-compose`.

**Checkpoint 2:** `docker run hello-world` prints the greeting, and `docker ps` runs without a permissions error.

---

## Part 3: Running Containers and the Core Commands

### Step 3.1: Run a web server in the foreground

```bash
docker run -p 80:80 nginx
```

The image `nginx` is not on the machine, so Docker pulls it from Docker Hub, then starts a container. The terminal stays attached and prints Nginx's log lines. Press `Ctrl+C` to stop it.

`-p 80:80` is the **port mapping**, in the form `host-port:container-port`. It publishes the container's port 80 on the VM's port 80. A container has its own private network, so without `-p` nothing outside it can reach what is running inside.

### Step 3.2: Run it in the background

```bash
docker run -d -p 8080:80 nginx
```

`-d` (detached) runs the container in the background and prints its ID. `-p 8080:80` maps VM port **8080** to container port **80**: the left number is the host side and the right number is the container side, so the container still listens on 80 internally, while you reach it on 8080.

```bash
curl localhost:8080
```

This returns Nginx's welcome page HTML, proof that the container is serving through the mapped port.

### Step 3.3: List, stop, and remove containers

```bash
docker ps                    # running containers only
docker ps -a                 # all containers, including stopped ones
docker stop d1               # stop a container
docker rm d1                 # remove a stopped container
```

`docker ps` prints one row per container:

```
CONTAINER ID   IMAGE   COMMAND                  CREATED         STATUS         PORTS                  NAMES
d1f3a9c2b7e0   nginx   "/docker-entrypoint.…"   2 minutes ago   Up 2 minutes   0.0.0.0:8080->80/tcp   quirky_turing
```

Docker generates a random name (`quirky_turing`) unless `--name` is given. A container can be referred to by its name or by its ID, and for the ID, **only enough leading characters to be unambiguous are needed**: `docker stop d1` works if exactly one container ID starts with `d1`.

Removing every container at once:

```bash
docker rm $(docker ps -aq)
```

`docker ps -aq` combines `-a` (all containers) with `-q` (quiet: print only the IDs). The `$(...)` substitutes that list of IDs into the `docker rm` command, the same substitution used in the scripting notes. Running containers refuse to be removed, so stop them first, or use `docker rm -f` to force it. `docker container prune` removes all stopped containers in one step.

### Step 3.4: Go inside a running container

```bash
docker exec -it d1 /bin/bash
```

`docker exec` runs an **additional command inside an already running container**. `-i` keeps input open and `-t` allocates a terminal, and together `-it` gives an interactive shell. The prompt changes to something like `root@d1f3a9c2b7e0:/#`, because the hostname inside a container is its ID. Try `ls /usr/share/nginx/html` to see the file the web server is serving, then `exit`. The container keeps running, because leaving the shell ends only the extra process you started, not the container's main one.

Small images sometimes lack Bash; in that case use `/bin/sh`.

Do not confuse this with `docker run -it ubuntu bash`, which creates a **new** container whose main process is the shell, and which therefore stops when the shell exits.

### Step 3.5: See which ports the machine is listening on

```bash
ss -tupln
```

This is the command from the networking notes, with new flag combinations: `-t` TCP, `-u` UDP, `-p` show the owning process, `-l` listening sockets only, `-n` numeric output. Typical output on this VM:

```
Netid  State   Recv-Q  Send-Q   Local Address:Port    Peer Address:Port  Process
udp    UNCONN  0       0            127.0.0.1:323          0.0.0.0:*
udp    UNCONN  0       0           127.0.0.54:53           0.0.0.0:*
udp    UNCONN  0       0        127.0.0.53%lo:53           0.0.0.0:*
udp    UNCONN  0       0     10.0.2.15%enp0s3:68           0.0.0.0:*
tcp    LISTEN  0       4096     127.0.0.53%lo:53           0.0.0.0:*
tcp    LISTEN  0       4096           0.0.0.0:22           0.0.0.0:*
tcp    LISTEN  0       511            0.0.0.0:80           0.0.0.0:*
tcp    LISTEN  0       4096        127.0.0.54:53           0.0.0.0:*
tcp    LISTEN  0       4096              [::]:22              [::]:*
tcp    LISTEN  0       511               [::]:80              [::]:*
```

Reading it:

- **`State`**: TCP shows `LISTEN` for a port waiting for connections. UDP has no connections, so an open UDP port is shown as `UNCONN`.
- **`Send-Q` on a LISTEN row** is the listen backlog, the number of pending connections allowed to queue. `4096` is typical for most services, and `511` is Nginx's default.
- **`127.0.0.53%lo:53` and `127.0.0.54:53`** are the local DNS resolver, reachable only from the machine itself (`127.x` is the loopback range; the `%lo` suffix names the loopback interface).
- **`0.0.0.0:22` and `[::]:22`** are SSH, listening on all IPv4 and all IPv6 addresses.
- **`10.0.2.15%enp0s3:68`** is the DHCP client that obtained the VM's address.
- **`127.0.0.1:323`** is the time-synchronization service's control port, local only.
- **`0.0.0.0:80` and `[::]:80`** are something listening on port 80 on every interface. That is what a published container port looks like from the outside.

The `Process` column is empty because the command ran without `sudo`. `sudo ss -tupln` fills it in, and is how to find out exactly which program owns a port.

The difference between `0.0.0.0` (reachable from other machines) and `127.0.0.1` (reachable only from the machine itself) is the same one from the networking notes, and it returns in the Flask application below.

**Checkpoint 3:** you have started Nginx detached on port 8080, fetched its page with `curl`, entered it with `docker exec`, stopped it, and removed it.

---

## Part 4: Build and Run Your Own Application

This part builds a small Flask web application into an image. **Flask** is a lightweight Python web framework. The project directory is separate from the earlier CI/CD project.

```
hello-docker/
├── app.py              the application
├── requirements.txt    its dependencies
├── Dockerfile          build instructions
└── .dockerignore       files to leave out of the build
```

### Step 4.1: Create the project and the application

```bash
mkdir ~/hello-docker
cd ~/hello-docker
nano app.py
```

```python
from flask import Flask

app = Flask(__name__)


@app.route("/")
def home():
    return """
    <h1>Hello, Docker!</h1>
    <p>My first containerized Python application.</p>
    """


@app.route("/about")
def about():
    return "<h2>Learning Docker step by step!</h2>"


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

What it does: `@app.route("/")` attaches the function below it to a URL, so `/` shows the greeting and `/about` shows the second message. The last line starts Flask's built-in server on port 5000.

The `host="0.0.0.0"` is essential in a container. The default, `127.0.0.1`, means "accept connections only from inside this same machine." Inside a container that means only from the container itself, so the published port would reach nothing. `0.0.0.0` accepts connections arriving from any direction. (Flask's built-in server is for development; real deployments use a production server such as gunicorn.)

### Step 4.2: List the dependencies

```bash
nano requirements.txt
```

```
flask
```

The application depends on Flask, so the image build needs to know to install it.

```bash
ls -la
```

**Checkpoint 4.1:** the directory contains `app.py` and `requirements.txt`.

### Step 4.3: Write the Dockerfile

```bash
nano Dockerfile
```

```dockerfile
# 1. Choose the base image
FROM python:3.12-slim

# 2. Set the working directory inside the container
WORKDIR /app

# 3. Copy the dependencies file
COPY requirements.txt .

# 4. Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# 5. Copy application code
COPY app.py .

# 6. Document the application port
EXPOSE 5000

# 7. Start the application
CMD ["python", "app.py"]
```

Every instruction is explained in Part 5. The order of the lines, in particular, is deliberate.

### Step 4.4: Write `.dockerignore`

```bash
nano .dockerignore
```

```
# Python virtual environments
venv/
.venv/

# Git files
.git/
.gitignore

# Python cache
__pycache__/
*.pyc
*.pyo

# Testing cache
.pytest_cache/

# Environment variables
.env

# Editor files
.vscode/
.idea/
```

This is the Docker counterpart of `.gitignore`, and the two are not interchangeable:

| File | Tells which tool | To leave out |
|---|---|---|
| `.gitignore` | Git | Files it should not track or upload |
| `.dockerignore` | Docker | Files it should not send into the build |

A file like `venv/` usually belongs in both. `.dockerignore` keeps the build fast and the image clean, but it is not a way to protect secrets. Credentials should not be placed in a project or an image in the first place.

### Step 4.5: Build the image

```bash
docker build -t hello-docker:1.0 .
```

| Part | Meaning |
|---|---|
| `docker build` | Build an image from a Dockerfile |
| `-t hello-docker:1.0` | Name the image `hello-docker` and give it the tag `1.0` |
| `.` | Use the current directory as the build context |

The output shows each instruction as a numbered step:

```
[+] Building 14.2s (10/10) FINISHED
 => [1/5] FROM docker.io/library/python:3.12-slim
 => [2/5] WORKDIR /app
 => [3/5] COPY requirements.txt .
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => [5/5] COPY app.py .
 => exporting to image
```

Docker downloaded the Python base image, then performed each instruction in order and saved the result.

```bash
docker images
```
```
IMAGE                 ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-docker:1.0      b1fb4a95a09f        198MB         48.3MB
hello-docker:latest   280346e9d0d6        198MB         48.3MB
hello-world:latest    8c1bdbe92e92       25.9kB         9.49kB    U
nginx:latest          d7651a0bea49        244MB         66.9MB    U
```

Reading this listing:

- **`DISK USAGE` and `CONTENT SIZE`** are the image's unpacked size on disk and its compressed size as stored and transferred.
- **`U` (in use)** marks an image that at least one container, running or stopped, was created from. That is why `hello-world` and `nginx` carry it and the hello-docker images do not yet.
- **Why two `hello-docker` rows.** Building once with plain `docker build -t hello-docker .` gives the image the tag `latest`, which Docker adds automatically when no tag is written. Building again with `:1.0` produced a second tag. They have different IDs because each build creates a new image record, even when the contents are identical. `latest` is only a default tag name and a convention; it does **not** mean "the newest version," and nothing updates it automatically.

### Step 4.6: Run the container

```bash
docker run -d -p 5000:5000 --name hello-docker-app hello-docker:1.0
```

| Part | Meaning |
|---|---|
| `-d` | Run in the background |
| `-p 5000:5000` | Map VM port 5000 to container port 5000 |
| `--name hello-docker-app` | Give the container a name instead of a random one |
| `hello-docker:1.0` | The image to create it from |

```bash
docker ps
```
```
CONTAINER ID   IMAGE              STATUS         PORTS                    NAMES
a1b2c3d4e5f6   hello-docker:1.0   Up 5 seconds   0.0.0.0:5000->5000/tcp   hello-docker-app
```

Test it from inside the VM first, since this always works:

```bash
curl localhost:5000
curl localhost:5000/about
```
```
<h1>Hello, Docker!</h1>
<p>My first containerized Python application.</p>
Learning Docker step by step!
```

### Step 4.7: Open it in the Windows browser

`hostname -I` shows the VM's address, but with VirtualBox's default NAT networking that address (`10.0.2.15`) is private and cannot be reached from Windows, the same limit met with SSH on Day 8. The fix is the same technique: a port forwarding rule.

In VirtualBox, open the VM's **Settings, Network, Adapter 1, Advanced, Port Forwarding** and add a rule: Name `Flask`, Protocol `TCP`, Host Port `5000`, Guest Port `5000`. Then browse on Windows to:

```
http://localhost:5000
http://localhost:5000/about
```

(With a Bridged Adapter instead, browse to `http://<vm-ip>:5000`.)

**Checkpoint 4.2:** both URLs show their messages.

### Step 4.8: Stop, restart, and remove

```bash
docker stop hello-docker-app
docker ps
docker ps -a
docker start hello-docker-app
docker rm hello-docker-app
```

| Command | What it does |
|---|---|
| `docker stop <name>` | Stops a running container but keeps it |
| `docker start <name>` | Starts an existing stopped container again |
| `docker restart <name>` | Stops and starts it |
| `docker rm <name>` | Deletes a stopped container |
| `docker rm -f <name>` | Stops and deletes in one step |
| `docker ps -a` | Lists all containers, including stopped ones |

A container moves through a lifecycle: **created, running, stopped (exited), removed**. A stopped container still exists, along with its writable layer, until it is removed. Anything written inside a container's own filesystem is lost when the container is removed, which is why durable data needs volumes (a later topic).

`docker stop` is the container version of the Day 4 signal rules: it sends `SIGTERM` (a polite request), waits 10 seconds, then sends `SIGKILL`. A program running as the container's first process without a handler for `SIGTERM` can ignore the polite request, so a stop that takes about ten seconds usually means exactly that.

Containers are created *from* images, not linked to them. Editing `app.py` changes nothing in a running container. To see a code change, rebuild the image and run a new container from it:

```bash
docker build -t hello-docker:1.1 .
docker run -d -p 5000:5000 --name hello-docker-app hello-docker:1.1
```

(The old container must be stopped and removed first, because the name and the port are already in use.)

---

## Part 5: Understanding the Dockerfile

### The instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Selects the base image everything else is added to |
| `WORKDIR` | Sets the working directory inside the image, creating it if needed; later instructions run from there |
| `COPY` | Copies files from your machine (the build context) into the image |
| `RUN` | Runs a command **while the image is being built** |
| `EXPOSE` | Documents which port the application listens on |
| `CMD` | The default command **when a container starts** |
| `ENTRYPOINT` | A fixed command the container always runs (compared with `CMD` below) |
| `ENV` | Sets an environment variable |

**Why `python:3.12-slim`?** The application needs Python. Starting from an official Python image avoids installing Python by hand inside an operating-system image. The `slim` variant leaves out many extra packages, so it is much smaller.

**`RUN` versus `CMD`:** `RUN` happens once, at build time, and its result is saved into the image (installing Flask). `CMD` happens every time a container starts (launching the application).

**`EXPOSE` does not publish anything.** It is documentation, telling readers and tools which port the container uses. Reaching the application still requires `-p` at run time. Leaving `EXPOSE` out would not break `-p`, and including it would not make the port reachable.

### Layers

An image is not one blob. It is a **stack of read-only layers**, and each instruction that changes the filesystem (`FROM`, `RUN`, `COPY`) produces one layer containing only what that step added or changed. Instructions that only record metadata (`CMD`, `EXPOSE`, `WORKDIR`) add no file content.

```
Layer 5   COPY app.py .                       (a few KB)
Layer 4   RUN pip install ...                 (Flask and its dependencies)
Layer 3   COPY requirements.txt .             (one small file)
Layer 2   WORKDIR /app
Layer 1   FROM python:3.12-slim               (the base image's own layers)
```

A container adds one thin **writable layer** on top of this stack. Changes made while it runs land there and the image underneath is never altered, which is why many containers can start from one image safely.

Layers are identified by hash and **shared**. Two images built on `python:3.12-slim` store that base only once on disk, and pulling an image skips any layer already present. To see an image's layers and their sizes:

```bash
docker history hello-docker:1.0
```

### The build cache, and why the order of lines matters

Docker saves the result of each build step. On the next build, if a step and **everything it depends on** is unchanged, Docker reuses the saved layer instead of redoing the work, and prints `CACHED`. The rule that makes order matter: **once one step changes, every step after it is rebuilt**, because later layers were built on top of the changed one.

For a `COPY` step, "what it depends on" means the contents of the files being copied.

Now the question of why `requirements.txt` and `app.py` are not copied in one command. This is possible:

```dockerfile
COPY requirements.txt app.py .       # one layer, both files
RUN pip install -r requirements.txt
```

It works, but it throws the cache away. That single layer depends on **both** files, so editing `app.py`, which changes every few minutes during development, invalidates it, and the `pip install` step after it must run again every time, even though the dependencies did not change. The Dockerfile in this project does the opposite:

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt     # slow, rarely changes
COPY app.py .                                          # fast, changes constantly
```

Here the slow installation layer depends only on `requirements.txt`. Editing `app.py` leaves layers 1 to 4 cached and rebuilds only the last one.

**Try it.** Edit the greeting in `app.py`, then run:

```bash
docker build -t hello-docker:1.1 .
```

The output now shows the difference:

```
 => CACHED [2/5] WORKDIR /app
 => CACHED [3/5] COPY requirements.txt .
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => [5/5] COPY app.py .
```

The build finishes in a second or two instead of re-downloading Flask. Then change `requirements.txt` instead and watch steps 3 and 4 rebuild.

The general principle of **layer cache optimization** is to order instructions from least to most frequently changing: base image, system packages, dependency installation, and application code last. Related habits:

- Keep `.dockerignore` accurate. `COPY . .` depends on every file, so a changed `.git` folder or a log file would invalidate the layer for no reason.
- Use `--no-cache-dir` with `pip`, as here, so pip's download cache is not stored in the layer.
- Combine steps that belong together in one `RUN` using `&&`, because a file deleted in a later layer still takes up space in the earlier layer that created it.
- Prefer small base images such as `-slim` variants.

### `CMD` versus `ENTRYPOINT`

Both define what runs when a container starts, and the difference is how they behave when arguments are given to `docker run`.

| | `CMD` | `ENTRYPOINT` |
|---|---|---|
| Role | The **default** command | The **fixed** executable |
| With extra arguments after the image name | The arguments **replace** it entirely | The arguments are **appended** to it |
| Overriding it | Just write another command | Requires the `--entrypoint` flag |

With `CMD ["python", "app.py"]`, this runs the default:

```bash
docker run hello-docker:1.0
```

and this replaces it entirely, running a different command in the same image:

```bash
docker run --rm hello-docker:1.0 python --version
```

(`--rm` deletes the container as soon as it exits.) With `ENTRYPOINT`, the extra words become arguments to the fixed program instead. The two are often combined, with `ENTRYPOINT` for the program and `CMD` for its default arguments:

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

`docker run image` then runs `python app.py`, while `docker run image other.py` runs `python other.py`.

Both have two forms, and the form matters:

- **Exec form**, a JSON list: `CMD ["python", "app.py"]`. The program runs directly as the container's main process, and receives signals such as the `SIGTERM` from `docker stop`.
- **Shell form**, plain text: `CMD python app.py`. It runs under `/bin/sh -c`, so the shell, not the program, is the main process, and signals may never reach the program.

Prefer the exec form.

### The build context

In `docker build -t hello-docker:1.0 .`, the final `.` is the **build context**: the directory whose files are made available to the build. Every `COPY` source is a path inside that directory. Consequences:

- A file outside the context cannot be copied in. `COPY ../secrets.txt .` fails, by design.
- A huge or cluttered context slows every build and can invalidate caches needlessly, which is what `.dockerignore` prevents.
- The Dockerfile itself does not need to sit at the root of the context. `-f path/to/Dockerfile` points at a different one.

---

## Part 6: Socket vs Port

The two words appear everywhere in Docker, and each has two meanings worth separating.

**Port.** A number from 0 to 65535 that identifies one service on a machine. An IP address finds the machine and the port finds the service on it: SSH is 22, HTTP is 80, HTTPS is 443, and Flask here uses 5000. Only one program can listen on a given port (per IP address and protocol) at a time, which is why starting a second container with `-p 8080:80` while something already uses 8080 fails.

**Network socket.** One endpoint of a network conversation: the combination of **IP address, port, and protocol** (for instance TCP, `0.0.0.0`, 5000). A port is part of a socket; a socket is the complete endpoint. The command `ss` is "socket statistics" for this reason, and every row in the earlier output was a socket.

**Unix domain socket.** A different kind, which looks like a file on disk and lets two programs **on the same machine** talk to each other without using the network at all. Docker uses one: the client reaches the daemon through `/var/run/docker.sock`.

```bash
ls -l /var/run/docker.sock
```
```
srw-rw---- 1 root docker 0 Dec 20 10:47 /var/run/docker.sock
```

The leading `s` is the file type, a socket (where `-` meant file and `d` meant directory in the permission notes). The owner is `root` and the group is `docker`, with read and write for both. This explains the installation step exactly: a user can talk to the daemon only if they can open this file, and joining the `docker` group is what grants that permission. It also explains why that group is so powerful, since anyone who can write to this socket can tell the daemon to do anything.

---

## Part 7: Pushing an Image to Docker Hub

Images live on one machine until they are pushed to a registry. This is the step the CI/CD pipeline from Day 10 automates.

1. Create a free account at `hub.docker.com`.
2. Create an **access token** under Account settings, Personal access tokens. A token is used in place of the password, can be limited in what it may do, and can be revoked on its own if it leaks.
3. Log in from the VM, pasting the token when asked for the password:
   ```bash
   docker login -u YOUR_DOCKERHUB_USERNAME
   ```
4. Give the image a name that includes the account, because the registry needs to know whose repository it belongs to:
   ```bash
   docker tag hello-docker:1.0 YOUR_DOCKERHUB_USERNAME/hello-docker:1.0
   ```
5. Push it:
   ```bash
   docker push YOUR_DOCKERHUB_USERNAME/hello-docker:1.0
   ```

The image then appears under your repositories on Docker Hub, and any machine with Docker can run it with one command, no source code needed:

```bash
docker run -d -p 5000:5000 YOUR_DOCKERHUB_USERNAME/hello-docker:1.0
```

This is the point of the whole workflow:

```
Dockerfile ──build──▶ Image ──push──▶ Registry ──pull──▶ Any server ──run──▶ Container
```

`docker login` saves the credentials in `~/.docker/config.json`, so treat that file, and the machine, accordingly. In the pipeline, the same username and token are the two Docker Hub secrets from Day 10.

---

## When Something Goes Wrong

| Symptom | Likely cause and fix |
|---|---|
| `permission denied ... /var/run/docker.sock` | The user is not in the `docker` group yet. Run `sudo usermod -aG docker $USER`, then `newgrp docker` or log in again. |
| `port is already allocated` or `address already in use` | Another container, or a program on the VM (such as the Nginx installed on Day 7), holds that host port. Choose another host port (`-p 8081:80`), or stop the other one. |
| `container name "/hello-docker-app" is already in use` | The old container still exists. `docker rm hello-docker-app` first. |
| The page works with `curl` inside the VM but not in the Windows browser | VirtualBox NAT. Add a port forwarding rule for the port, as in Step 4.7. |
| The page does not load even inside the VM | The app is listening on `127.0.0.1` inside the container. Use `host="0.0.0.0"`. |
| The container exits immediately | `docker ps -a` shows it; `docker logs <name>` shows why. |
| `COPY failed: file not found` | The file is outside the build context, or `.dockerignore` excludes it. |
| Every build re-installs all dependencies | `COPY` of the code comes before the dependency install; reorder as in Part 5. |
| `docker: command not found` | The install did not complete; repeat Part 2 and check each step's output. |

---

## Command Reference

| Command | Purpose |
|---|---|
| `docker run <image>` | Create and start a container |
| `docker run -d -p H:C --name N <image>` | Run detached, publish a port, choose a name |
| `docker run -it <image> /bin/sh` | New container with an interactive shell |
| `docker ps` / `docker ps -a` | List running / all containers |
| `docker stop` / `start` / `restart <name>` | Control a container |
| `docker rm <name>` / `docker rm -f <name>` | Remove a stopped / any container |
| `docker rm $(docker ps -aq)` | Remove all containers |
| `docker exec -it <name> /bin/bash` | Open a shell inside a running container |
| `docker logs <name>` | Show a container's output |
| `docker inspect <name>` | Show a container's full configuration as JSON |
| `docker images` | List local images |
| `docker pull <image>` | Download an image without running it |
| `docker build -t name:tag .` | Build an image from the Dockerfile in this directory |
| `docker history <image>` | Show an image's layers |
| `docker rmi <image>` | Remove an image |
| `docker tag <src> <new-name>` | Add another name to an image |
| `docker login` / `docker push <image>` | Authenticate to a registry / upload an image |
| `ss -tupln` | Show listening network ports |
