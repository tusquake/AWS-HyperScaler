# 059. Container Fundamentals

> A container packs your app and everything it needs into one portable box that runs the same on a laptop, a server, or AWS. This topic teaches the ideas before you use ECS or EKS.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (everything runs on your own computer with Docker or a compatible tool)

---

## 🧠 In plain English (real-world analogy)

Think of a **shipping container on a cargo ship**. Before standard containers, each cargo (bananas, cars, furniture) needed special handling at every port. Now everything goes in the same steel box. Ships, trains and trucks all know how to carry the box, and nobody cares what is inside.

A **software container** does the same for apps. Your app, its libraries and its settings go in a box. Any computer that can run containers can run the box, and the app does not care what is on the host.

| Shipping analogy | Container term |
|---|---|
| The standard steel box | **Container** (a running instance of an image) |
| The packing list and recipe for the box | **Dockerfile** |
| The sealed, ready-to-ship box template | **Image** |
| The warehouse that stores box templates | **Registry** (for example Amazon ECR) |
| The ship, train or truck | The **host** (a server) running a **container runtime** |
| A port crane that lifts boxes on and off | The **runtime** (containerd, Docker Engine) |
| The harbour master who decides which ship takes which box | An **orchestrator** (ECS, Kubernetes) |

> 💡 **Where the analogy breaks:** a steel box has its own walls. A container does **not** have its own operating system kernel. It shares the host's kernel and is isolated by Linux features. This makes containers light and fast, but less isolated than a virtual machine.

---

## 🤔 Why does this exist?

- **"It works on my machine."** Different library versions on different computers cause bugs. A container ships the exact versions with the app.
- **Virtual machines are heavy.** A VM carries a full guest operating system (gigabytes, minutes to boot). A container carries just the app and libraries (megabytes, starts in about a second).
- **Packing density.** You can run many containers on one server, using the hardware better.
- **Fast, repeatable deploys.** Build once, run the same image in test and production.
- **Foundation for microservices and automation.** Orchestrators like ECS and Kubernetes can only manage workloads that look the same, and containers give them that.

---

## ⚡ In one minute

- A **container** is a normal Linux process, isolated and limited by the kernel features **namespaces** (what it can see) and **cgroups** (how much it can use).
- An **image** is a read-only, layered package of files. A container is a running copy of an image.
- You describe an image in a **Dockerfile** and build it with `docker build` (or `docker buildx`, `finch`, `podman`, `nerdctl`).
- Images are stored in a **registry** (Docker Hub, Amazon ECR) and pulled by tag or digest.
- Containers are **ephemeral**: when one stops, its writable layer is gone. Keep data in volumes or external services.
- One container usually runs **one main process** and logs to standard output.
- On AWS you run containers with [ECS](../061-ecs-overview/README.md), [EKS](../063-eks-overview-and-architecture/README.md), App Runner, or Lambda container images, usually with images in [ECR](../060-ecr/README.md).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Container** | A running, isolated process created from an image |
| **Image** | A packaged, read-only template: files plus metadata (start command, ports) |
| **Layer** | One step of an image. Layers are stacked and cached, and shared between images |
| **Dockerfile** | Text file with build steps (`FROM`, `COPY`, `RUN`, `CMD`) |
| **Registry** | A server that stores and serves images |
| **Repository** | A named group of related image versions in a registry (`my-app`) |
| **Tag** | A human label on an image version (`1.4.2`, `latest`). Tags can move |
| **Digest** | A content hash (`sha256:...`) that identifies an image exactly and never changes |
| **Namespace (Linux)** | Kernel feature that gives a process its own view of processes, network, mounts, users |
| **cgroup** | Kernel feature that limits CPU, memory and I/O for a group of processes |
| **Runtime** | Software that creates and runs containers (containerd, CRI-O, runc underneath) |
| **OCI** | Open Container Initiative: the open standard for image format and runtime |
| **Volume** | Storage that outlives a container |
| **Orchestrator** | Software that decides where containers run, restarts them, and scales them |
| **Sidecar** | A helper container running next to the main one (logging, proxy) |

---

## 🟢 Level 1 - Beginner: the basics

### Containers versus virtual machines

```mermaid
flowchart TB
  subgraph VM[Virtual machines]
    HW1[Hardware] --> HV[Hypervisor]
    HV --> G1[Guest OS 1 and App A]
    HV --> G2[Guest OS 2 and App B]
  end
  subgraph CT[Containers]
    HW2[Hardware] --> OS[One host OS kernel]
    OS --> RT[Container runtime]
    RT --> C1[App A and libs]
    RT --> C2[App B and libs]
  end
```

| | Virtual machine | Container |
|---|---|---|
| Includes its own kernel | Yes | No, shares the host kernel |
| Size | Gigabytes | Megabytes to a few hundred MB |
| Start time | Tens of seconds to minutes | Under a few seconds |
| Isolation strength | Strong (hardware level) | Good (kernel level), weaker than VMs |
| Typical use | Different OSes, strong tenant isolation | Packaging and scaling apps |
| AWS example | EC2 instance | Task in ECS, Pod in EKS |

AWS often uses **both**: containers run inside EC2 instances, or inside lightweight **microVMs** (Firecracker, used by Fargate and Lambda) to get VM-grade isolation with container-like speed.

### How a container really works (under the hood)

A container is **not** a tiny VM. It is a normal process on the host that the Linux kernel treats specially:

1. **Namespaces** give the process its own view of the system:
   - PID namespace: it thinks it is process number 1 and cannot see other processes.
   - Network namespace: its own network interface and IP.
   - Mount namespace: its own filesystem view, built from the image.
   - UTS, IPC and user namespaces: own hostname, own shared memory, own user IDs.
2. **cgroups** (control groups) limit resources: "this process may use at most 0.5 CPU and 512 MB memory". If it uses more memory than its limit, the kernel kills it (you will see this as **OOMKilled**, exit code 137).
3. **Union filesystem (overlay)** stacks read-only image layers and gives the container one thin writable layer on top. This is why starting a container is fast: no copying, just stacking.
4. **Capabilities and seccomp** reduce which system calls and privileges the process may use.

**Why this design?** Sharing the kernel removes the cost of booting an OS. Layers let you reuse the same base files across hundreds of images. Isolation by the kernel means the "box" is built from features Linux already had.

### Images and layers

A Dockerfile is a recipe. Each instruction makes a layer.

```dockerfile
# Dockerfile for a tiny Python web app
FROM python:3.12-slim          # layer 1: base OS and Python
WORKDIR /app                   # layer 2: set working folder
COPY requirements.txt .        # layer 3: dependency list
RUN pip install --no-cache-dir -r requirements.txt   # layer 4: install deps
COPY app.py .                  # layer 5: your code
EXPOSE 8080                    # documents the port (does not publish it)
USER 1000                      # do not run as root
CMD ["python", "app.py"]       # the start command
```

Why the order matters: Docker caches each layer. If only `app.py` changes, layers 1-4 come from cache and the build takes seconds. Put things that change **least** at the top, and things that change **most** at the bottom.

```mermaid
flowchart TB
  L5[Writable container layer] --> L4[app.py]
  L4 --> L3[pip packages]
  L3 --> L2[requirements.txt]
  L2 --> L1[python:3.12-slim base]
```

### What happens when you run an image

1. The runtime checks whether the image is on the host. If not, it **pulls** it from the registry, downloading only missing layers.
2. It stacks the layers read-only and adds a writable layer.
3. It creates namespaces and cgroups.
4. It starts the **command** from the image as process 1 inside those namespaces.
5. When that process exits, the container stops.

That last point is important: **a container lives exactly as long as its main process.** No process, no container.

### Tags versus digests

- A **tag** like `my-app:1.4.2` is a pointer someone can move. `latest` is only a convention; it does **not** mean the newest.
- A **digest** like `my-app@sha256:3a7f...` is the hash of the content. It always points to the same bits.
- Production rule: deploy by **immutable tag** (a version or git commit) or by digest, never `latest`.

### First hands-on (local, free)

You need Docker Desktop, or Finch, Podman or Rancher Desktop (commands below use `docker`; the others accept almost the same syntax).

1. Run a ready-made image:

```bash
docker run --rm -p 8080:80 nginx:1.27
```

Open `http://localhost:8080`. ✅ **You should see:** the "Welcome to nginx!" page. In the terminal you see access logs when you refresh.

2. In another terminal, look around:

```bash
docker ps                      # running containers
docker images                  # images on this computer
docker logs <container-id>     # what the process printed
docker exec -it <container-id> sh   # open a shell inside
ps aux                         # inside: you see only nginx, not your laptop's processes
```

3. Build your own. Create `app.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class H(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"hello from a container\n")

HTTPServer(("0.0.0.0", 8080), H).serve_forever()
```

Create an empty `requirements.txt`, use the Dockerfile above, then:

```bash
docker build -t my-app:1.0 .
docker run --rm -p 8080:8080 my-app:1.0
curl http://localhost:8080
```

✅ **You should see:** `hello from a container`.

**What just happened?** Docker read your Dockerfile, built five layers into an image called `my-app:1.0`, created a container with its own namespaces and a writable layer, started `python app.py` as process 1, and mapped your laptop port 8080 to the container port 8080. Stop it with Ctrl+C and the container is deleted (`--rm`).

---

## 🟡 Level 2 - Practitioner: using it for real

### Writing good Dockerfiles

| Practice | Why |
|---|---|
| Use a small base image (`-slim`, `alpine`, or distroless) | Smaller download, fewer vulnerabilities |
| Pin versions (`python:3.12.7-slim`, not `python`) | Repeatable builds |
| Multi-stage builds | Compile in a big image, copy only the result to a tiny final image |
| Run as non-root (`USER`) | A hacked process cannot do as much |
| One process per container | Easy scaling, restart and logging |
| Log to stdout and stderr | Platforms collect these streams automatically |
| Use a `.dockerignore` | Keep `.git`, `node_modules`, secrets out of the build context |
| Keep secrets out of images | Anyone who can pull the image can read every layer |
| Add a `HEALTHCHECK` or health endpoint | Orchestrators need to know if it is alive |

Multi-stage example (Go app, final image only a few MB):

```dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian12
COPY --from=build /out/server /server
USER 65532
ENTRYPOINT ["/server"]
```

### ENTRYPOINT versus CMD

- `ENTRYPOINT` is the program that always runs.
- `CMD` supplies default arguments (and can be replaced at run time).
- Use the **exec form** (`["python","app.py"]`) so signals like SIGTERM reach your app. The shell form (`CMD python app.py`) wraps it in `sh`, which often swallows signals and causes slow, forced shutdowns.

### Networking, ports and environment

```bash
docker run -d --name web -p 8080:80 -e APP_ENV=dev nginx:1.27   # publish a port, set a variable
docker network create appnet
docker run -d --name db --network appnet -e POSTGRES_PASSWORD=devonly postgres:16
docker run -d --name api --network appnet my-app:1.0            # api can reach "db" by name
```

- Containers on the same user-defined network find each other by **name** (built-in DNS).
- `-p host:container` publishes a port. Without it, the container port is only reachable from other containers.
- Configuration comes from **environment variables** or mounted files. Never bake environment-specific values into the image.

### Storage

| Option | Survives container removal? | Use for |
|---|---|---|
| Writable layer (default) | No | Temporary files |
| **Volume** (`-v mydata:/var/lib/postgresql/data`) | Yes | Databases in local dev, shared data |
| **Bind mount** (`-v $PWD:/app`) | Yes (it is your folder) | Live code editing in development |
| `tmpfs` | No | Sensitive temporary data in memory |

On AWS, durable data goes to services like [EFS and FSx](../../05-storage-and-databases/049-efs-and-fsx/README.md), EBS volumes, [RDS](../../05-storage-and-databases/053-rds/README.md) or S3. Treat the container filesystem as disposable.

### Limits

```bash
docker run --rm -m 256m --cpus 0.5 my-app:1.0
```

- `-m 256m` memory limit. If the app goes beyond it, the kernel kills it (**OOMKilled**, exit code 137).
- `--cpus 0.5` CPU limit. CPU limits **throttle** (slow down) rather than kill.
- ECS task sizes and Kubernetes `requests` and `limits` are the same idea written in the orchestrator's language.

### Image registries and Docker Hub rate limits

Docker Hub limits anonymous and free pulls. Production systems on AWS usually keep their own copies in **Amazon ECR** (see [060 ECR](../060-ecr/README.md)) and can use an ECR **pull-through cache** for upstream registries. This avoids rate-limit failures at 3 a.m. during a scale-out.

### Architectures: amd64 and arm64

AWS Graviton processors use **arm64**. An image built on an Apple Silicon laptop is arm64 by default and will fail on an x86 server with `exec format error`, and the reverse is true too. Build for the platform you run, or build **multi-architecture** images:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t my-app:1.0 .
```

Arm instances (Graviton) often give better price-performance, which makes multi-arch builds worth the effort.

### Docker Compose for local multi-container setups

```yaml
services:
  api:
    build: .
    ports: ["8080:8080"]
    environment:
      DB_HOST: db
    depends_on: [db]
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: devonly
    volumes: ["pgdata:/var/lib/postgresql/data"]
volumes:
  pgdata:
```

`docker compose up` starts both. This is for **development**. In AWS you replace it with ECS or EKS definitions.

### Security basics

1. **Scan images** for known vulnerabilities (ECR offers scanning; open-source tools such as Trivy also work).
2. **Do not run as root** and drop extra Linux capabilities.
3. **Read-only root filesystem** where possible (`--read-only`).
4. **Never put credentials in a Dockerfile or image.** Use IAM roles at run time (ECS task role, EKS Pod Identity) and Secrets Manager.
5. **Pin and update base images** regularly; an old base image is a known vulnerability factory.
6. **Sign images** (supply-chain safety) in mature setups.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Container exits immediately | Main process ended (crash, or it forked to background) | `docker logs`; run in foreground; check the `CMD` |
| `exec format error` | Wrong CPU architecture for the host | Build for the right platform or multi-arch |
| Exit code 137 | OOMKilled or force-killed after SIGTERM timeout | Raise memory limit; handle SIGTERM; check memory leaks |
| `port is already allocated` | Host port in use | Change the left side of `-p` |
| `permission denied` writing a file | Non-root user, folder owned by root | `chown` in the Dockerfile, or write to `/tmp` |
| Cannot reach another container | Not on the same network, or used `localhost` | Use a shared network and the container name |
| Image is huge (1 GB+) | Big base image, build tools left in | Slim base, multi-stage builds, `.dockerignore` |
| Build is slow every time | Cache busted by copying code before installing dependencies | Reorder: copy dependency file, install, then copy code |

---

## 🔴 Level 3 - Architect: designing with it

### Where containers fit on AWS

```mermaid
flowchart LR
  DEV[Developer builds image] --> ECR[(ECR registry)]
  ECR --> ECS[ECS tasks]
  ECR --> EKS[EKS pods]
  ECR --> LAM[Lambda container function]
  ECR --> AR[App Runner service]
  ECS --> FG[Fargate or EC2 capacity]
  EKS --> NODES[EC2 nodes or Fargate or Auto Mode]
```

### Choosing where to run a container (preview of later topics)

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| ECS on Fargate | No servers, simple model | Less control, no privileged containers | Most web services and batch jobs on AWS |
| ECS on EC2 | Full host control, cheaper at high steady load, GPUs | You patch and scale the hosts | Large steady fleets, special hardware |
| EKS | Standard Kubernetes, big ecosystem, portability | More complexity and cost | Teams already on Kubernetes, multi-cloud |
| App Runner | Easiest, from image or source to HTTPS URL | Fewer knobs, fewer network patterns | Small web apps and APIs |
| Lambda container image | Event-driven, scales to zero, up to 10 GB image | 15 minute limit, cold starts | Event handlers that need custom dependencies |
| Plain EC2 with Docker | Total control | You build everything | Rare; legacy or special cases |

See [069 ECS vs EKS vs App Runner](../069-ecs-vs-eks-vs-app-runner/README.md) for a deeper decision guide.

### Design principles ("twelve-factor" for containers)

1. **Stateless processes.** Any container can die and be replaced. Store state outside.
2. **Config in the environment.** Same image in dev, test, prod; only variables differ.
3. **Logs as streams.** Write to stdout; the platform ships them (CloudWatch Logs, FireLens).
4. **Fast start, graceful stop.** Start in seconds; on SIGTERM finish in-flight requests and exit within the orchestrator's grace period (ECS default stop timeout is 30 seconds; Kubernetes default grace period is 30 seconds).
5. **Disposable and replaceable.** Never SSH in to fix a container; fix the image and redeploy.
6. **Dev and prod parity.** The container is the artifact that moves through environments.
7. **Health checks.** Liveness (is it alive?) and readiness (can it serve?) are separate ideas.

### Image supply chain

| Step | Control |
|---|---|
| Base image | Trusted, minimal, pinned by digest |
| Build | CI builds from source; no developer laptops pushing to prod |
| Scan | Basic and enhanced vulnerability scanning in ECR |
| Sign and verify | Sign images; admission policies reject unsigned ones |
| Store | Private registry, immutable tags, lifecycle policies |
| Run | Non-root, read-only filesystem, least-privilege IAM role per workload |
| Update | Rebuild regularly to pick up base image patches |

### Isolation and multi-tenancy

- Containers share a kernel. A kernel exploit can break out. For **untrusted** code or strict tenant separation, add VM-level isolation: Fargate runs each task in its own Firecracker microVM, and Lambda does the same for functions. With plain EC2 nodes, put different trust levels on different nodes or accounts.
- Use **separate AWS accounts** for strong boundaries (prod versus dev), not just separate containers.

### Reliability patterns

- **Immutable deploys**: ship a new image, replace old containers (rolling or blue/green), roll back by redeploying the old tag.
- **Resource requests and limits**: set both, from measurements. No limits lets one noisy container starve its neighbours; limits that are too low cause OOM kills and throttling.
- **Graceful shutdown and `PreStop` hooks**: avoid dropped requests during deploys.
- **Retry with backoff** for startup dependencies instead of crashing in a tight loop.

### Cost levers

1. **Right-size** CPU and memory per container from real metrics.
2. **Graviton (arm64)** for typically better price per performance, if your stack supports it.
3. **Small images** pull faster, scale faster, and cost less in registry storage and data transfer.
4. **Spot capacity** (Fargate Spot or EC2 Spot) for fault-tolerant jobs.
5. **Pull from ECR in the same Region**; pulls through NAT gateways cost money, so use ECR VPC endpoints for private clusters.
6. **Lifecycle policies** to delete old images.

### Quotas and limits to know

- Image layer and repository limits live on the ECR page (see [060 ECR](../060-ecr/README.md)).
- Fargate task sizes, ECS and EKS limits are in their own topics.
- Docker Hub pull limits apply to anonymous and free accounts.

### When NOT to containerize

- A heavy stateful database you do not want to manage: use [RDS or Aurora](../../05-storage-and-databases/053-rds/README.md).
- Tiny event handlers where Lambda without containers is simpler.
- GUI desktop apps and software tied to special kernel modules.
- Teams that cannot operate the platform: a managed option (App Runner, Fargate) beats a self-run cluster.

### Alternatives and equivalents

| Concept | AWS | Google Cloud | Azure |
|---|---|---|---|
| Registry | ECR | Artifact Registry | Azure Container Registry |
| Simple container platform | App Runner | Cloud Run | Container Apps |
| Orchestrator (own) | ECS | (none, GKE only) | (none, AKS only) |
| Managed Kubernetes | EKS | GKE | AKS |
| Serverless container compute | Fargate | Cloud Run / GKE Autopilot | Container Apps / ACI |

Other runtimes: Podman (daemonless), containerd, CRI-O, and Finch (AWS's open-source client for macOS).

### Anti-patterns

1. **Using `latest` in production.** You cannot tell what is running or roll back reliably.
2. **Fat "VM-style" containers** with SSH and many processes inside.
3. **Secrets baked into images** or passed in build arguments (they remain in image history).
4. **Writing important data to the container filesystem.**
5. **Giant images** (build tools, caches, full OS) shipped to production.
6. **Running as root and privileged** for convenience.
7. **No resource limits**, then wondering why one pod takes down a node.
8. **Rebuilding "the same" tag** with different content, so the same tag means different things on different hosts.

---

## 🌍 Real-world example

**Story:** A small team ships a Python API. Before containers, deploys meant SSH-ing into three EC2 instances, running a script, and hoping libraries matched. Once a week a deploy failed because one server had a different OpenSSL version.

```mermaid
flowchart LR
  G[git push] --> CI[CI build image tagged with commit]
  CI --> SC[Scan for vulnerabilities]
  SC --> R[(ECR repository)]
  R --> T[Staging runs the image]
  T --> P[Production runs the same image digest]
```

**Numbers and reasoning:**

- The first image was 1.1 GB (full `python:3.12` base, build tools left in, tests copied). Pull time on a new node was about 40 seconds. After switching to `-slim`, multi-stage builds and a `.dockerignore`, it was 180 MB and pulled in about 6 seconds, so scale-out during a traffic spike became about 30 seconds faster.
- Switching the fleet from x86 to Graviton (a multi-arch build took one extra CI step) cut compute cost for the same workload by roughly 20 percent in their measurements (verify for your own workload).
- Deploys became: build once, tag with commit SHA, run the same image in staging and production. "Works on staging but not prod" dropped to configuration mistakes only, which are visible in the environment variables.
- Rollback became "deploy the previous tag", taking minutes instead of a re-install.

The container did not make the app better; it made the **delivery repeatable**.

---

## 🧹 Clean up

Everything in this topic is local. Remove containers, images and volumes you made:

```bash
docker ps -a                     # see leftovers
docker rm -f web db api          # remove the named containers from the examples (ignore "no such container")
docker rmi my-app:1.0 nginx:1.27 # remove images
docker volume rm pgdata          # remove the example volume if it exists
docker network rm appnet         # remove the example network
docker system df                 # see how much space Docker still uses
```

No AWS charges were created in this topic.

---

## ⚠️ Common mistakes

1. Thinking a container is a small VM and installing SSH, cron and many services inside.
2. Using `latest` tags in production.
3. Copying all source code before installing dependencies, which breaks the cache.
4. Baking passwords or API keys into the image.
5. Using the shell form of `CMD`, so SIGTERM never reaches the app.
6. Forgetting that container storage is temporary.
7. Building on an Apple Silicon laptop and deploying to x86 (or the reverse) without multi-arch builds.
8. Running as root with no memory limit.
9. Using `localhost` to reach another container instead of its name or service address.

---

## ✅ Check yourself

**Beginner**

1. What is the difference between an image and a container?
2. Why does a container stop when its main process ends?
3. What do namespaces and cgroups do?

<details><summary>Answers</summary>

1. An image is a read-only template. A container is a running instance of it, with a thin writable layer on top.
2. A container is just that process (with isolation). When the process exits, there is nothing left running.
3. Namespaces limit what the process can see (processes, network, filesystem). cgroups limit how much CPU, memory and I/O it can use.
</details>

**Architect**

4. Your service is OOMKilled every few hours in production but never locally. How do you investigate?
5. How do you let a team ship images safely and quickly to a regulated production environment?

<details><summary>Answers</summary>

4. Check the memory limit versus real usage (metrics, not guesses), compare load profile, check for leaks or caches that grow, runtime heap settings (for example JVM sizing versus container limit), and whether the limit is per container or per task. Raise the limit or fix the leak; set the runtime to respect container memory.
5. CI-only builds from source, pinned minimal base images, vulnerability scanning, image signing and admission checks, immutable tags and digests, private registry with lifecycle policies, per-workload IAM roles, and promotion of the same digest through environments with audit trails.
</details>

---

## 🎤 Interview questions

1. **Container versus VM?**
   <details><summary>Answer</summary>A VM virtualizes hardware and runs its own OS kernel. A container shares the host kernel and is isolated using namespaces and cgroups, so it is smaller and faster to start but has weaker isolation. Fargate gives container workflow with microVM isolation.</details>
2. **What are image layers and why do they matter?**
   <details><summary>Answer</summary>Each Dockerfile step creates a read-only layer. Layers are cached and shared, so builds and pulls are faster and storage is saved. Ordering the Dockerfile so stable steps come first maximizes cache reuse.</details>
3. **Tag versus digest?**
   <details><summary>Answer</summary>A tag is a movable label. A digest is a content hash that always identifies the same image. Use immutable tags or digests in production.</details>
4. **How do you keep secrets out of containers?**
   <details><summary>Answer</summary>Do not put them in the image or build args. Inject at run time from Secrets Manager or Parameter Store, and use IAM roles for AWS access (task role, Pod Identity).</details>
5. **What is a multi-stage build?**
   <details><summary>Answer</summary>A Dockerfile with several FROM stages: build in a large image, copy only the final artifacts into a small runtime image. It reduces size and attack surface.</details>
6. **Why must containers handle SIGTERM?**
   <details><summary>Answer</summary>Orchestrators send SIGTERM before killing a container during deploys or scale-in. Handling it lets the app finish requests and close connections; otherwise it is force-killed after the grace period and requests fail.</details>

---

## 📚 Official docs

- [What is Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [Docker overview](https://docs.docker.com/get-started/docker-overview/)
- [Open Container Initiative](https://opencontainers.org/)
- [Containers on AWS](https://aws.amazon.com/containers/)

---

## 🔗 Related topics

- Previous: [058 Database Migration Service](../../05-storage-and-databases/058-database-migration-service/README.md)
- Next: [060 ECR](../060-ecr/README.md)
- Related: [061 ECS overview](../061-ecs-overview/README.md), [063 EKS overview and architecture](../063-eks-overview-and-architecture/README.md), [069 ECS vs EKS vs App Runner](../069-ecs-vs-eks-vs-app-runner/README.md)
